# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/CoreFoundation/CFArray.h

## Purpose
This stub header models the CoreFoundation `CFArray` API for GCC tests that cannot or should not depend on platform SDK headers. It provides opaque array reference types, callback structures, and the standard immutable/mutable array function declarations expected by Objective-C and Objective-C++ tests.

## Important APIs/Data Structures
The primary opaque types are `CFArrayRef` and `CFMutableArrayRef`, both based on `struct __CFArray`. The callback system is central: `CFArrayCallBacks` contains `retain`, `release`, `copyDescription`, and `equal` hooks, and the predefined `kCFTypeArrayCallBacks` constant models standard retain/release behavior.

The file declares creation APIs such as `CFArrayCreate`, `CFArrayCreateCopy`, `CFArrayCreateMutable`, and `CFArrayCreateMutableCopy`; query APIs like `CFArrayGetCount`, `CFArrayGetValueAtIndex`, and `CFArrayContainsValue`; and mutation APIs such as `CFArrayAppendValue`, `CFArrayInsertValueAtIndex`, `CFArrayReplaceValues`, and `CFArraySortValues`.

## Control Flow
As a header, the file defines API shape rather than executable logic. Its conceptual flow groups declarations by lifecycle: create arrays, inspect them, apply a callback over ranges, query the type ID, then mutate mutable arrays.

That organization mirrors how CoreFoundation code typically progresses at runtime and helps tests pull in only the symbol names and typedefs needed for parsing or semantic checks.

## Dependencies
`CFArray.h` includes `CFBase.h`, so it depends on common CoreFoundation scalar types, `CFRange`, `CFTypeID`, allocator declarations, and `CFComparatorFunction`. It also depends on `CFStringRef` transitively, because callback typedefs use `CFStringRef` for description hooks.

Within this subset, it is a dependency of `CFLocale.h` and `CFString.h`, which use `CFArrayRef` in higher-level APIs.

## Integration Points
This header integrates with other CoreFoundation stubs through shared opaque-reference conventions and callback patterns. It matches the naming and signature style expected by code that bridges `CFArray` with Foundation collections or uses CoreFoundation function-based APIs from Objective-C++.

For the GCC testsuite, the key integration point is parser compatibility: code can mention `CFArrayRef`, `CFRange`, callback structs, and mutation/query functions without needing the real SDK.

## Risks
Only declarations are provided here, not implementations, so link- or runtime-complete behavior depends on the surrounding test harness or on tests never calling these functions. The stub surface may also omit newer platform additions that modern SDKs expose.

The callback-based API assumes external definitions for allocator and type constants that are not shown in this file. If those supporting declarations drift, parsing or type relationships can fail indirectly.

## Test/Build Signals
There are no DejaGnu directives in this header. The main build signal is that it uses `CF_EXPORT`, `CF_EXTERN_C_BEGIN`, and opaque CoreFoundation typing conventions from `CFBase.h`, indicating it is intended as a drop-in declaration layer.

Its presence in the shared GNUStep stub tree signals that tests including `CFArray` should compile in a controlled, SDK-independent way.
