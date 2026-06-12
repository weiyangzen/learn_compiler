# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/GNUstepBase/NSNumber+GNUstepBase.h

## Purpose
This category header declares the GNUstep `+valueFromString:` convenience constructor on `NSNumber`. The file is used as a compact example of category declarations plus Foundation/GNUstep include layering.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `NSNumber(GNUstepBase)`. Key methods/selectors: `valueFromString:`. Important macros/constants: `INCLUDED_NSNumber_GNUstepBase_h`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `GSVersionMacros.h`, `../Foundation/NSValue.h`.

## Integration points
The header mirrors GNUstep Base API surface and is included by shared Objective-C/Objective-C++ tests to exercise parsing and compatibility behavior against GNUstep-style declarations.

## Risks
Key risks are the declarations are compatibility facades, so signature mismatches would surface only when downstream tests include them.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
