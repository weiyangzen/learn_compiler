# Research: sources/gcc/gcc/testsuite/objc.dg/special/load-category-1.h

## Purpose
This header declares the classes and helper hook for tests that verify `+load` execution when a category is defined in a different translation unit from its class.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `TestClass1`, `TestClass2`.

## Control flow
This header itself has no executable flow; it supplies declarations that surrounding `.m` tests implement and then exercise through Objective-C runtime startup hooks such as `+load`.

## Dependencies
The file is largely self-contained and depends mostly on the surrounding testsuite include path.

## Integration points
The file integrates into GCC's Objective-C testsuite as shared support code for multiple testcases in the same directory family.

## Risks
Key risks are the declarations are compatibility facades, so signature mismatches would surface only when downstream tests include them.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
