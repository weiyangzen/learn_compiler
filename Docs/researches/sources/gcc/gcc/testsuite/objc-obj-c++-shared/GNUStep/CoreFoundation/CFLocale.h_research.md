# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/CoreFoundation/CFLocale.h

## Purpose
This stub header declares the CoreFoundation locale API subset used by tests. It models locale references, property keys, calendar identifiers, language-direction enums, and creation/query functions while staying independent of the host SDK.

## Important APIs/Data Structures
The main opaque type is `CFLocaleRef`. The file defines `CFLocaleLanguageDirection` values and exports many property-key constants such as `kCFLocaleMeasurementSystem`, `kCFLocaleCurrencyCode`, `kCFLocaleIdentifier`, and version-gated quotation-delimiter keys.

Important function families include locale creation (`CFLocaleCopyCurrent`, `CFLocaleCreate`, `CFLocaleCreateCopy`, `CFLocaleGetSystem`), metadata queries (`CFLocaleGetValue`, `CFLocaleGetIdentifier`, `CFLocaleCopyDisplayNameForPropertyValue`), ISO/identifier utilities (`CFLocaleCopyISOCountryCodes`, `CFLocaleCreateCanonicalLocaleIdentifierFromString`, `CFLocaleCreateComponentsFromLocaleIdentifier`), and Windows locale-code conversion helpers under newer API levels.

## Control Flow
The file is enclosed in `#if OS_API_VERSION(MAC_OS_X_VERSION_10_3, GS_API_LATEST)`, so its first control gate is compile-time API availability. Inside that boundary, declarations are grouped by conceptual operations: properties and constants, locale creation, system metadata retrieval, language queries, identifier construction, and type-ID access.

This structure communicates how callers would typically move from obtaining a locale to inspecting or transforming its identifiers and values.

## Dependencies
`CFLocale.h` includes `CFBase.h`, `CFArray.h`, and `CFDictionary.h`. It depends on `CFStringRef`, `CFTypeRef`, `UInt32`, and other CoreFoundation basics, plus the `OS_API_VERSION` macro family supplied through GNUstep version headers.

It is itself included by `CFString.h`, which needs locale types for locale-aware search and comparison APIs.

## Integration Points
The file connects CoreFoundation strings, arrays, and dictionaries through locale-aware APIs. It is also one of the clearer examples of the stub layer emulating Apple’s availability-driven declaration style.

For GCC tests, this matters because locale-aware `CFString` APIs and constant declarations must remain parseable in Objective-C++ mode even when the real SDK headers are not used.

## Risks
The heavy use of availability macros means declaration visibility can change significantly with configuration. Tests that assume newer constants or functions exist without matching the emulated API level may break unexpectedly.

As a stub, the file also omits implementation and potentially newer platform symbols. That is acceptable for parsing-focused tests but limits fidelity beyond that.

## Test/Build Signals
The enclosing `OS_API_VERSION` gate and many version-gated constants/functions are the dominant build signals. They show that this header is meant to mimic platform evolution across macOS releases.

Its dependency on `CFArray` and `CFDictionary`, and its reuse by `CFString`, mark it as a mid-level integration header in the local CoreFoundation hierarchy.
