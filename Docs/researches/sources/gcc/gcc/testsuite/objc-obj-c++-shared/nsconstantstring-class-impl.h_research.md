# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/nsconstantstring-class-impl.h

## Purpose
This implementation header provides a tiny `NSConstantString` class for bare NeXT runtime environments that do not ship Foundation. It lets constant-string codegen tests link and send basic `cString` and `length` messages.

## Important APIs/data structures
Key methods/selectors: `cString`, `length`. C helpers or runtime shims: `objc_constant_string_init`.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `objc_constant_string_init`.

## Dependencies
Local headers: `nsconstantstring-class.h`. System headers: `<string.h>`.

## Integration points
The file integrates into GCC's Objective-C testsuite as shared support code for multiple testcases in the same directory family.

## Risks
Key risks are runtime-version branching can drift if platform macros change; the declarations are compatibility facades, so signature mismatches would surface only when downstream tests include them.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
