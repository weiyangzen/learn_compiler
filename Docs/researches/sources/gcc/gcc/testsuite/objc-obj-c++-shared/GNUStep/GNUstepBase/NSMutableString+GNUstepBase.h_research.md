# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/GNUstepBase/NSMutableString+GNUstepBase.h

## Purpose
This category header declares GNUstep convenience mutators on `NSMutableString`, mainly for prefix/suffix deletion and whitespace trimming. It is representative API coverage for category parsing under the shared Objective-C test headers.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `NSMutableString(GNUstepBase)`. Key methods/selectors: `deleteSuffix:`, `deletePrefix:`, `immutableProxy`, `replaceString:`, `trimLeadSpaces`, `trimTailSpaces`, `trimSpaces`. Important macros/constants: `INCLUDED_NSMutableString_GNUstepBase_h`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `GSVersionMacros.h`, `../Foundation/NSString.h`.

## Integration points
The header mirrors GNUstep Base API surface and is included by shared Objective-C/Objective-C++ tests to exercise parsing and compatibility behavior against GNUstep-style declarations.

## Risks
Key risks are the declarations are compatibility facades, so signature mismatches would surface only when downstream tests include them.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
