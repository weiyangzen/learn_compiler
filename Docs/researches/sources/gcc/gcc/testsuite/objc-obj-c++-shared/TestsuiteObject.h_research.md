# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/TestsuiteObject.h

## Purpose
This file defines a minimal root class used by Objective-C tests that must not depend on a runtime-provided `Object` base class. It gives the testsuite a stable allocation and naming surface across runtimes.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `TestsuiteObject`. Key methods/selectors: `initialize`, `new`, `alloc`, `init`, `free`, `class`, `superclass`, `name`, `retain`, `release`. Important macros/constants: `_TESTSUITE_OBJECT_H_`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
The file is largely self-contained and depends mostly on the surrounding testsuite include path.

## Integration points
The file integrates into GCC's Objective-C testsuite as shared support code for multiple testcases in the same directory family.

## Risks
Key risks are the declarations are compatibility facades, so signature mismatches would surface only when downstream tests include them.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
