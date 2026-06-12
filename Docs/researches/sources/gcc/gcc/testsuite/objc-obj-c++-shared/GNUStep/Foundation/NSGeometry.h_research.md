# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/Foundation/NSGeometry.h

## Purpose
This header defines the fundamental geometry types and inline helpers used by the local Foundation subset. It provides `NSPoint`, `NSSize`, `NSRect`, edge constants, optional `NSEdgeInsets`, and a large set of inline geometry utilities that Objective-C and Objective-C++ code can compile against without system AppKit/Foundation geometry headers.

## Important APIs/Data Structures
The primary structs are `NSPoint`, `NSSize`, and `NSRect`, along with pointer/array aliases under certain API levels. `NSRectEdge` and optionally `NSEdgeInsets` define supporting geometry concepts, and constants such as `NSZeroPoint`, `NSZeroRect`, and `NSZeroSize` provide canonical zero values.

Important APIs include inline constructors `NSMakePoint`, `NSMakeSize`, `NSMakeRect`, and `NSEdgeInsetsMake`, plus a large family of inline accessors such as `NSMaxX`, `NSMaxY`, and related geometry operations declared later in the header. `MAX` and `MIN` helper macros are also defined locally when absent.

## Control Flow
The header’s main logic is conditional compilation around `IN_NSGEOMETRY_M`, which chooses between `extern` declarations and inline definitions so the same header can provide both public inline utilities and source-level implementations. Additional `OS_API_VERSION` gates control availability of edge-inset types and related APIs.

At the API level, the conceptual flow is straightforward: construct geometry primitives, inspect coordinates and extents, and use inline helpers for calculations.

## Dependencies
`NSGeometry.h` imports `GSVersionMacros.h`, `<objc/objc.h>`, and `NSString.h`. It depends on `CGFloat`, `NSUInteger`, and other runtime/base types established by `NSObjCRuntime.h` and the broader Foundation stub stack.

Within this subset, `NSValue.h` depends on these geometry structs for boxed value APIs.

## Integration Points
This header bridges plain C structs into the object system by pairing naturally with `NSValue` boxing/unboxing methods. It also provides inline functions that compiler front ends can parse and type-check directly, which is useful for Objective-C++ coverage.

Because geometry types often appear in signatures and constants, this file is part of the low-level vocabulary shared across Foundation-like APIs even though it is not a collection or object header.

## Risks
The header uses GNU statement-expression forms in `MAX` and `MIN`, which may be compiler-extension-sensitive. Its inline/external dual-mode setup also means signature mismatches between header and implementation could become visible only later.

Only part of the file was inspected directly here, so while the declared intent is clear, some later helper APIs are outside the visible snippet and should be treated as part of the same inline-utility pattern rather than exhaustively cataloged.

## Test/Build Signals
Key signals include `IN_NSGEOMETRY_M`, the inline constructor trio, and the constant geometry values. The reliance on `GSVersionMacros.h` and `OS_API_VERSION` shows that the file is designed to emulate Apple-style API availability while remaining self-hosted in the testsuite.

Its use by `NSValue.h` makes it an important low-level dependency for typed object wrappers.
