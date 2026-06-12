# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/nsconstantstring-class.h

## Purpose
This header declares the minimal `NSConstantString` layout and class reference used by the bare-runtime string shim. It mirrors the pieces GCC's tests need from Foundation without pulling in the real framework.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `NSConstantString`. Key methods/selectors: `initialize`, `cString`, `length`. Important macros/constants: `_test_suite_nsconstantstring_class_h_`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `objc-test-suite-types.h`.

## Integration points
The file integrates into GCC's Objective-C testsuite as shared support code for multiple testcases in the same directory family.

## Risks
Key risks are runtime-version branching can drift if platform macros change; the declarations are compatibility facades, so signature mismatches would surface only when downstream tests include them.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
