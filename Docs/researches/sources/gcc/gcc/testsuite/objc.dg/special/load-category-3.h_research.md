# Research: sources/gcc/gcc/testsuite/objc.dg/special/load-category-3.h

## Purpose
This header provides a second `+load` ordering scenario over the same three-class chain, with helper callbacks used by the surrounding test modules to assert step ordering.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `TestClass1`, `TestClass2:TestClass1`, `TestClass3:TestClass2`.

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
