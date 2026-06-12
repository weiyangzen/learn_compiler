# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/GNUstepBase/NSString+GNUstepBase.h

## Purpose
This category header adds GNUstep string formatting and trimming helpers on `NSString`. It is a compact compatibility surface for method signatures that use `va_list`, ranges, and Foundation string types.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `NSString(GNUstepBase)`. Key methods/selectors: `stringWithFormat:`, `stringByDeletingPrefix:`, `stringByDeletingSuffix:`, `stringByTrimmingLeadSpaces`, `stringByTrimmingTailSpaces`, `stringByTrimmingSpaces`, `stringByReplacingString:`, `substringFromRange:`. Important macros/constants: `INCLUDED_NSString_GNUstepBase_h`.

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
