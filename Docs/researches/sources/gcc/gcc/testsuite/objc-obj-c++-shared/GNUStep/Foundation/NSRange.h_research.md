# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/Foundation/NSRange.h

## Purpose
This header defines the `NSRange` structure and its common helper functions for the local Foundation stub environment. It gives tests the standard range vocabulary used by arrays, strings, and other indexed containers, including inline constructors and set-like range operations.

## Important APIs/Data Structures
The central data structure is `struct _NSRange` with `location` and `length` fields, plus the `NSRangePointer` alias under newer API levels. Important helpers include `NSMaxRange`, `NSLocationInRange`, `NSMakeRange`, `NSEqualRanges`, `NSUnionRange`, and `NSIntersectionRange`.

The exported helper `_NSRangeExceptionRaise()` is also important: `NSMakeRange` uses it to signal overflow when `location + length` wraps. String conversion helpers `NSStringFromRange` and `NSRangeFromString` round out the public API surface.

## Control Flow
The header uses the same inline-versus-extern pattern as `NSGeometry.h`, controlled by `IN_NSRANGE_M`. Most operations are `static inline` by default for efficiency, while an implementation file can include the header with external definitions.

At the API level, control flow is simple and arithmetic-driven: construct ranges, test membership, combine ranges, intersect them, and raise an exception helper on overflow in `NSMakeRange`.

## Dependencies
`NSRange.h` imports `GSVersionMacros.h` and `NSObject.h`. It forward-declares `NSException` and `NXConstantString`, and it depends on `NSUInteger`, `BOOL`, and `NSString` being available through the broader Foundation environment.

Within this subset, `NSArray.h`, `NSString.h`, and `NSValue.h` all depend on `NSRange`.

## Integration Points
`NSRange` is shared infrastructure for collection and string APIs. It appears in `NSArray` indexed methods, string search and substring APIs, and `NSValue` boxing support, making this header a core low-level building block across the Foundation stub set.

For GCC tests, its inline helpers also provide useful coverage for Objective-C++ parsing of C structs, static inline functions, exception-raising helper declarations, and NSString conversion functions.

## Risks
The documentation text around fencepost behavior is explanatory rather than normative, so callers still need to interpret range semantics carefully. Overflow detection in `NSMakeRange` depends on unsigned arithmetic behavior and on `_NSRangeExceptionRaise()` being defined elsewhere.

As with other inline-heavy headers, any mismatch between inline declarations and external implementations could surface only at link time.

## Test/Build Signals
Key signals include `IN_NSRANGE_M`, the inline arithmetic helpers, and the exported exception/string conversion hooks. The file clearly exists to provide both parser-visible declarations and efficient inline semantics.

Its widespread use across collection and string stubs makes successful parsing here important to much of the subset.
