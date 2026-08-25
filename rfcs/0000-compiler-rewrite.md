Jordan Henderson
25/08/2026

# SuperCollider's Ergonomics Initiative

SuperCollider's core language hasn't seem many updates since 2002. Since then, a vast number of language tools and design practices have evolved across other languages, many of which can be applied to SuperCollider to improve the user's experience, make the language easier to learn, and provide useful information when an error occurs which guides the user to the required fix. 

In 2017 the language 'Rust' launched their ergonomics initiative. Despite being a very complex language, Rust is one of the most loved languages due to its focus on ergonomics and friendly — while useful — diagnostics. Additionally, Rust is known as one of the most friendly, welcoming, and inclusive communities. Perhaps the structure of the language and the way one interacts with the compiler is reflected in the way individuals interact in a community, and perhaps SuperCollider can further expand and improve its community by adopting a similar ergonomic language. 

To do this, the parser and compiler need to be rewritten, a process that has already started and users should start seeing the impact of this in 3.15. This is a huge and complex task as we must ensure backwards compatibly and that the *vast* majority of older code still functions. Unfortunately, due to SuperCollider's lack of 'private' members or methods, this cannot be 100%, but our aim is to get as close to that as possible, or any alterations to the code are as *minimal* as possible. This means that most users will get these ergonomics improvements for free.

We are asking for your help to raise funds to make this project happen. 

Here are some examples of the user facing improvements that will be possible after the compiler rewrite:

## Type Deduction & Hints  
By looking at how certain variables are used, the compiler can make a guess about the type. 

```supercollider
Cat {
   meow { ^1 + 1 }
   gobble { ^2 + 2 }
   beCrazy { "crazy".postln }
}


f = { |a|
   a.meow;
   a.gobble;
   a.be 
}
```
### Hints

For the argument `a` in the function `f`, the compiler can look through all the classes and their methods, see that no other class has both a `meow` and a `gobble` method, and deduce that `a` must be a `Cat`. This means it can provide an autocomplete hint, allowing a hint of `a.beCrazy` to be suggested from `a.be`.  Since the compiler knows exactly what method is called, when you hover of the method with the mouse/cursor, the documentation for this can appear in a pop-up window, and a link to the full documentation can be provided.

Additionally, at the call sight, if the compiler can see that `f` is not reassigned, then a hint that you must provide a `Cat` to the function can be provided. 

This does four important things:
1. It makes writing code quicker.
2. It removes the possibility of a 'typo' mistake, making code a little bit less error prone.
3. It makes learning and exploring the code faster
4. It makes the documentation easier to navigate. 
 
A similar functionality already exists in SuperCollider, but it has to show all the classes that have a similar method name, it isn't capable of combining the methods into a set, and deducing which class implements all of these. 

### Improved Performance

With type deduction, the compiler can 'inline' these methods, copying their definition into the function body,  essentially turning the code into the following, which is significantly quicker as calling a method is quite slow in SuperCollider.
```supercollider
f = { |a|
   if (a.class === Cat) { // implemented as a bytecode
      1 + 1;
      2 + 2;
      "crazy".postln
   } {
      a.meow;
      a.gobble;
      a.beCrazy
   }
}
```




## Better Errors

In 3.15, syntax errors and runtime errors have already seen improvements showing where in the source code the error occurs. With this compiler rewrite errors will be even more helpful, identifying not just what is wrong, but adding helpful suggestions that try to guide the user towards a solution. This will happen as both a direct code suggestion, i.e., `did you mean x?` and by providing links to common issues where more complex errors have occurred.

## Potential Future Features

*Some of these are just suggestions right now and meant to illustrate the far reaching consequences of this project.*

Perhaps the most exciting feature of this compiler rewrite is that it will improve the code base, making this more accessible for  others to understand, but also allowing future changes to the language to be easily made. 

#### String Formatting

This is a feature common in all modern languages, it allows you to format strings easily. Here is a possible example.
```supercollider
var creature = "cat";
var says = "meow";
s"hello, I am a {creature} and I say {says}.".postln // hello, I am a cat and I say meow.
```

### DSL Tooling

We might also consider adding domain specific language support, as this is quite a common tool used in SuperCollider. This might take the form of a class that implements language tools, such as error detection and syntax highlighting, which the IDE can call as you edit the code, allowing for language tooling in your own custom DSL.

```supercollider
Lilypond : DSL {
   highlightCode { ... }
   errorDetection { ... }
   errorSuggestion { ... }
}

...
// Highlights the notes, durations, dynamics and articulations in unique colours 
LilyPond #>> af4/p/< bf2 c4\f #<<
```

### Explicit types

SuperCollider's classes confusingly merge together the concept of an interface and it's implementation. In SuperCollider you can always pass any object to any function, but when you write the function, you are often only writing for a single interface. By explicitly stating what interface you expect, this allows the compiler to turn method deduction into errors if they don't match. 

```supercollider
Cat {
   meow { ^1 + 1 }
   gobble { ^2 + 2 }
   beCrazy { "crazy".postln }
}

f = { |a: Cat|
   a. // provides hints for `meow`, `gobble` and `beCrazy`
   a.woof // highlights this as an error, cats do not woof!
}
```

### Language Server Plugins

All of these language tools will be provided through an LSP interface. Although there already are a few excellent language servers for SuperCollider, by integrating it into the compiler and officially supporting it, we will be able to provide both more power through code introspection and centralise the efforts. To ensure we don't miss out on any features offered by those projects, the intention is to allow extending the language server with SuperCollider code. This will be an optional feature for the language server as it isn't always appropriate for every code editor. It is through these plugins that we can offer features like `SynthDef` name hints, and similar features. 
