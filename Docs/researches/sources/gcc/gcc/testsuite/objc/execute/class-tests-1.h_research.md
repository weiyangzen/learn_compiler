# Research: sources/gcc/gcc/testsuite/objc/execute/class-tests-1.h

## Purpose
This header provides common assertions for Objective-C class identity, naming, allocation, and superclass relationships. Many execute tests call into it instead of duplicating basic runtime checks.

## Important APIs/data structures
C helpers or runtime shims: `test_is_class`, `test_superclass`, `test_class_name`, `test_allocate`, `test_instances`, `test_deallocate`, `test_object_class`, `test_class_with_superclass`.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `test_is_class`, `test_superclass`, `test_class_name`, `test_allocate`, `test_instances`, `test_deallocate`, `test_object_class`, `test_class_with_superclass`.

## Dependencies
Local headers: `../../objc-obj-c++-shared/runtime.h`. System headers: `<stdio.h>`, `<stdlib.h>`.

## Integration points
The file plugs directly into the shared Objective-C testsuite support layer under `objc-obj-c++-shared` and is reused by execute or runtime-compatibility tests rather than by production library code.

## Risks
Key risks are most failures terminate immediately, which makes latent diagnostic differences easy to miss until runtime.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
