# Research: sources/gcc/gcc/testsuite/objc.dg/special/unclaimed-category-1.h

## Purpose
This header declares a root class plus three separate categories so the testsuite can verify that categories defined away from the primary class implementation are still claimed and loaded correctly.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `TestClass`, `TestClass(A)`, `TestClass(B)`, `TestClass(C)`. Key methods/selectors: `D`, `A`, `B`, `C`.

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
