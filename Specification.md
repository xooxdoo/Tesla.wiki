:warning: more details comming ...

====

# Content

1. [Introduction](#Introduction)
  1. [What is Tesla](#What-is-Tesla)
  2. [Motivation](#Motivation)
  3. [Features](#Features)

# Introduction

## What is Tesla ?

Tesla is a statically typed declarative language based on JavaScript.

## Motivation

- Enable re-usability of existing JavaScript code base
- Integration with the Web, NPM and NodeJS

> After some hair pulling with a project I was working on, using TypeScript which is a great tool by the way but
> being a JavaScript super set comes with a cost, the ugly parts and re-implementing of design pattern that are specific to vanilla JavaScript.
> TypeScript should now implement any pattern coming from the community even if it is flawed.
> *Tesla will take another route by letting you build on a hopefully flawless ground but also build on top of already available code base without letting go of good code disciplines*
> **@xooxdoo**

## Features

**Code re-usability**
- project structure + manifest format

  **:warning: TODO** *@xooxdoo manifest should define to entry point which will contained the facade of the project for JS and the main function, deps resolution will start from it*

- a single bundle file with UMD<sup title="Universal Module Definition">?</sup>

**ES.NEXT<sup>[\[1\]](#1)</sup> features counterparts**

**:warning: TODO** *includes promise, generators, async, observables, decorators*

**Object oriented programming**
- Classes
- Interfaces
- Mixins
- "Type assertion"
- explicit `override`
- implicit overloading *unlike TypeScript `do it your self` overloading* *involves "Type assertion"*
- class defaults management *unlike TypeScript `you must call super`*

**JavaScript code base re-usability**
- "virtual classes"

  **:warning: TODO** *@xooxdoo illustrate the idea*

- "extern definitions"

  **:warning: TODO** *@xooxdoo illustrate the idea*

- "project's facade"

**Speed**
- Function explicit and implicit inlining
- Unused internal code omition
- asm syntaxe *involves ASM.js*

  **:warning: TODO** *@xooxdoo illustrate the idea*

# Compiler Target

Tesla compiler will target ES5 strict mode as follows
```JavaScript

"use strict";    // strict Prolog, and what restrictions it comes with.
const ...;       // for type definition, and unaltered automatically outputted variables.
var ...;         // grouped at start of surrounding scope function, __XX$temp for temporary vars.
__XX$root        // refers to global or window or self, used by extern imports, and JS exports
                 // IIFE module pattern
__XX$out         // CommonJS exports internal equivalent
__XX$in          // refers to a helper function used to import extern Tesla dependencies
__XX$extends     // memics ES6 extends declaration no more no less
Symbol           // used when needed with poly-fill
Map, Set         // used when needed with poly-fill
Object. ...      // used for object configuration

```
**XX**: *a unique id for the current project based on time has two hexadecimal digits*

> __XX is used to ensure that your Tesla code will not refer to helper functions, internal variable or temporary variable by accident
> **@xooxdoo**

# Notes

<dl>
  <a name="1"></a>
  <dt>ES.NEXT?<dt>
  <dd>
    ES.NEXT was the name for ES5 and ES Harmony, Harmony became later ES6 and ES7 and much later ES2015 and ES2016.
    > In this specification context it refers to the current Tesla compiler target and beyond.
    > **@xooxdoo**
  </dd>
</dl>