# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/Foundation/NSDate.h

## Purpose
This header declares the GNUStep `NSDate` API surface used by the testsuite. It models absolute and relative time construction, comparison, string description, natural-language parsing, and reference-date conversions for Objective-C and Objective-C++ compilation.

## Important APIs/Data Structures
The key scalar type is `NSTimeInterval`, a `double`, along with the exported constants `NSSystemClockDidChangeNotification` and `NSTimeIntervalSince1970`. The main class is `NSDate`, which conforms to `NSCoding` and `NSCopying`.

Important methods include factory constructors like `+date`, `+dateWithTimeIntervalSince1970:`, `+dateWithTimeIntervalSinceNow:`, `+distantPast`, and `+distantFuture`; initializers such as `-initWithTimeIntervalSinceReferenceDate:`; and comparison or formatting methods like `-compare:`, `-earlierDate:`, `-description`, and `-descriptionWithLocale:`.

## Control Flow
The conceptual flow starts with constructing an `NSDate` from the current time, a string, or a relative offset. Callers then compare dates, derive shifted dates, or obtain textual representations.

Some APIs are version-gated with `OS_API_VERSION`, especially natural-language parsing helpers and newer convenience methods like `+dateWithTimeInterval:sinceDate:`. The header itself is declarative, but the method grouping reflects that lifecycle.

## Dependencies
`NSDate.h` imports `GSVersionMacros.h`, `NSObjCRuntime.h`, and `NSObject.h`. It forward-declares related Foundation classes such as `NSArray`, `NSDictionary`, `NSString`, `NSTimeZone`, and `NSCalendarDate`.

Within this subset, it relies on the broader Foundation type system established by `NSObject.h` and `NSObjCRuntime.h`. `NSObject.h` also imports `NSDate.h` later in its own declaration stack.

## Integration Points
This header integrates with Foundation serialization, comparison ordering, locale-aware description methods, and time-zone/calendar support through forward declarations. It is part of the core object model rather than a standalone utility.

For GCC tests, it contributes parser coverage for a classic Objective-C class interface with many overload-like factory forms, version-gated APIs, and descriptive documentation about time-reference conventions.

## Risks
Natural-language parsing behavior is only documented, not implemented here, so tests should treat those methods as declaration surfaces rather than guaranteed runtime functionality. The API also carries historical OpenStep vs. Mac OS X behavioral notes, which suggests semantic differences across environments.

Because the file is broad but incomplete relative to a full Foundation implementation, relying on undocumented or category-based extensions would be risky in this stub environment.

## Test/Build Signals
Signals include the exported `NSTimeIntervalSince1970` constant, the mix of absolute and relative constructors, and several `OS_API_VERSION` guards. The comments explicitly describe reference dates and compatibility behavior, which indicates the stub is meant to preserve source-level expectations rather than full runtime fidelity.

Its position as a core Foundation class makes successful parsing here useful for many higher-level tests.
