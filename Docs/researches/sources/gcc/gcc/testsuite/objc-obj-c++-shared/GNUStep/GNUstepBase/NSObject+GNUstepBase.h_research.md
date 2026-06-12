# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/GNUstepBase/NSObject+GNUstepBase.h

## Purpose
This category-heavy header extends `NSObject` with GNUstep behavioral helpers, cleanup hooks, and memory-footprint protocols. It is one of the richest shared headers in this group and exercises category parsing, macros, and Objective-C method declarations extensively.

## Important APIs/data structures
Declared Objective-C interfaces/categories: `NSObject(GNUstepBase)`, `NSObject(MemoryFootprint)`, `NSObject(GSAtExit)`, `NSObject(GSCleanup)`. Key methods/selectors: `compare:`, `isInstance`, `makeImmutableCopyOnFail:`, `makeImmutable`, `notImplemented:`, `subclassResponsibility:`, `shouldNotImplement:`, `sizeInBytesExcluding:`, `atExit`, `leak:`, `leakAt:`, `registerAtExit`, and 3 more. Important macros/constants: `INCLUDED_NSObject_GNUstepBase_h`, `GS_IMMUTABLE`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `GSVersionMacros.h`, `../Foundation/NSObject.h`. Key macros: `GS_IMMUTABLE`.

## Integration points
The header mirrors GNUstep Base API surface and is included by shared Objective-C/Objective-C++ tests to exercise parsing and compatibility behavior against GNUstep-style declarations.

## Risks
Key risks are the declarations are compatibility facades, so signature mismatches would surface only when downstream tests include them; most failures terminate immediately, which makes latent diagnostic differences easy to miss until runtime.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
