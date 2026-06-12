# Research: sources/gcc/gcc/testsuite/objc/execute/class-tests-2.h

## Purpose
This header provides common assertions for Objective-C method presence and simple accessor behavior. It is the method-focused companion to `class-tests-1.h`.

## Important APIs/data structures
C helpers or runtime shims: `test_that_class_has_instance_method`, `test_that_class_has_class_method`, `test_accessor_method`.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `test_that_class_has_instance_method`, `test_that_class_has_class_method`, `test_accessor_method`.

## Dependencies
Local headers: `../../objc-obj-c++-shared/runtime.h`. System headers: `<stdio.h>`, `<stdlib.h>`.

## Integration points
The file plugs directly into the shared Objective-C testsuite support layer under `objc-obj-c++-shared` and is reused by execute or runtime-compatibility tests rather than by production library code.

## Risks
Key risks are most failures terminate immediately, which makes latent diagnostic differences easy to miss until runtime.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
