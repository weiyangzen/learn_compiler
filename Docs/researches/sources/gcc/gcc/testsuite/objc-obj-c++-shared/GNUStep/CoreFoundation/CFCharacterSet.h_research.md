# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/CoreFoundation/CFCharacterSet.h

## Purpose
This stub header declares the CoreFoundation `CFCharacterSet` and `CFMutableCharacterSet` interfaces needed by tests that reference character classification or string-search APIs. It mirrors the opaque-reference and function-based style of CoreFoundation while remaining lightweight enough for local testsuite use.

## Important APIs/Data Structures
The main opaque types are `CFCharacterSetRef` and `CFMutableCharacterSetRef`. The enum `CFCharacterSetPredefinedSet` is the core data definition, exposing predefined categories such as control, whitespace, decimal digit, letter, punctuation, and version-gated additions like `kCFCharacterSetSymbol` and `kCFCharacterSetNewline`.

The API surface is split across creation (`CFCharacterSetCreateWithCharactersInRange`, `...InString`, `...WithBitmapRepresentation`), lookup (`CFCharacterSetGetPredefined`), query (`CFCharacterSetIsCharacterMember`, `...IsLongCharacterMember`, `...IsSupersetOfSet`), and mutable operations (`CFCharacterSetAddCharactersInRange`, `Intersect`, `Invert`, `Union`).

## Control Flow
This is a declaration-only header, but its organization reflects expected usage flow. Callers create or fetch a set, inspect membership or relationships, then optionally construct a mutable copy and apply mutations.

Preprocessor control also matters: several APIs are hidden behind `OS_API_VERSION(...)` checks, so the available declaration set changes with the configured emulated platform level.

## Dependencies
`CFCharacterSet.h` includes `CFBase.h` and `CFData.h`. It depends on `CFRange`, `CFTypeID`, `UniChar`, `UTF32Char`, `CFStringRef`, and `CFDataRef` types provided elsewhere in the stub stack.

It is itself a dependency of `CFString.h`, which uses character-set APIs for search functionality such as `CFStringFindCharacterFromSet`.

## Integration Points
The header integrates directly with string and locale functionality in the local CoreFoundation model. Tests can mention character sets as opaque values, pass them into string search APIs, or refer to predefined category constants without needing real SDK headers.

It also demonstrates how the stub environment models Apple availability gating through `OS_API_VERSION`, making it relevant to parser coverage in Objective-C++ mode.

## Risks
The declarations are compatibility-oriented and may not match every newer SDK addition. Conditional enumeration values can also shift source expectations if tests assume a symbol exists without matching the configured `OS_API_VERSION`.

Because only declarations are present, runtime behavior is outside the file’s scope; link or execution tests would need real implementations elsewhere.

## Test/Build Signals
The presence of version-gated enum members and function declarations is the main build signal. This file is clearly intended for API-shape compatibility rather than standalone execution.

Clean parsing of its availability macros and opaque types is important because `CFString.h` and related test sources build on it.
