# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/Foundation/NSValue.h

## Purpose
This header declares `NSValue` and `NSNumber` for the GNUStep Foundation stub environment. It provides object wrappers for raw bytes, pointers, geometry structs, ranges, and scalar numeric types so code can use boxed values in object collections and APIs.

## Important APIs/Data Structures
`NSValue` declares generic boxing methods such as `+value:withObjCType:`, `+valueWithNonretainedObject:`, `+valueWithPointer:`, `+valueWithRange:`, `+valueWithRect:`, `+valueWithSize:`, and `+valueWithPoint:`. It also provides corresponding accessors like `-getValue:`, `-objCType`, `-pointerValue`, `-rangeValue`, `-rectValue`, `-sizeValue`, and `-pointValue`.

`NSNumber` subclasses `NSValue` and adds a wide set of factory methods, initializers, scalar accessors, string conversion methods, and `-compare:` for numeric ordering. The header ties these APIs to Objective-C runtime type encodings via `@encode(...)`.

## Control Flow
The conceptual flow is box then unbox: callers create an `NSValue` or `NSNumber` from primitive data, store or pass it as an object, and later recover the typed value through the matching accessor. `NSNumber` adds conversion-oriented access flow, allowing the same stored value to be read back in different scalar forms.

Availability gating adds a smaller compile-time flow, exposing some methods only under higher API levels.

## Dependencies
`NSValue.h` imports `GSVersionMacros.h`, `NSObject.h`, `NSGeometry.h`, and `NSRange.h`. It forward-declares `NSString` and later imports `../GNUstepBase/NSNumber+GNUstepBase.h`, which lies outside the listed subset.

Within this subset, it depends directly on the geometry and range low-level types and is the target of the `F-NSValue.h` wrapper.

## Integration Points
This header bridges plain C data and Objective-C object APIs. It integrates with `NSArray` and other object containers conceptually, with `NSGeometry` and `NSRange` concretely, and with Objective-C runtime type encodings through `objCType`.

For GCC tests, it is useful because it combines Objective-C classes, C struct types, runtime encoding strings, and overloaded families of scalar constructors/accessors in one place.

## Risks
The documentation warns that raw pointer-backed values require the pointed-to memory to remain valid, which is an important semantic hazard. The header is also declaration-only, so the actual conversion and equality behavior of `NSNumber` is not visible here.

Because the file imports extension headers outside the listed subset, the complete practical surface is broader than what is shown directly.

## Test/Build Signals
Strong signals include the `@encode(...)`-based API contract, the geometry/range boxing helpers, and the large set of numeric factory/accessor methods on `NSNumber`. These declarations indicate the file is meant to exercise both Objective-C object syntax and C type interop.

Its role as the backend selected by `F-NSValue.h` makes it part of the shared Foundation compatibility layer for many tests.
