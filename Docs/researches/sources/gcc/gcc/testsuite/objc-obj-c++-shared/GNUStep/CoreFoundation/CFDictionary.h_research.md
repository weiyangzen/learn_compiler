# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/CoreFoundation/CFDictionary.h

## Purpose
This header supplies the local declaration model for CoreFoundation dictionaries. It gives GCC tests opaque dictionary types, callback structures, and the expected immutable/mutable function family so code can parse against `CFDictionary` APIs without relying on system headers.

## Important APIs/Data Structures
The core opaque types are `CFDictionaryRef` and `CFMutableDictionaryRef`. Two callback structures define customization points: `CFDictionaryKeyCallBacks` and `CFDictionaryValueCallBacks`, each holding retain/release/description hooks, plus equality and hashing for keys.

Predefined callback constants include `kCFCopyStringDictionaryKeyCallBacks`, `kCFTypeDictionaryKeyCallBacks`, and `kCFTypeDictionaryValueCallBacks`. The function surface covers creation, querying, iteration via `CFDictionaryApplyFunction`, type ID lookup, and mutable operations such as `CFDictionaryAddValue`, `RemoveValue`, `ReplaceValue`, and `SetValue`.

## Control Flow
The header organizes declarations by usage stage: create a dictionary, examine membership or counts, apply a callback over entries, get the type ID, then mutate a mutable dictionary. That mirrors the conceptual runtime flow even though the header itself contains no executable logic.

The callback architecture also implies an external control flow model where ownership and equality decisions are delegated to caller-provided functions.

## Dependencies
`CFDictionary.h` includes `CFBase.h`. It depends on types such as `CFIndex`, `CFHashCode`, `CFStringRef`, `CFTypeID`, and `CFAllocatorRef` supplied by the broader CoreFoundation stub environment.

Within this subset, `CFLocale.h` and `CFString.h` depend on dictionary declarations for locale components and format options.

## Integration Points
The header integrates with the rest of the CoreFoundation stubs by reusing the same opaque-reference and callback conventions as `CFArray.h`. It also connects to locale and string APIs that accept dictionaries as configuration or decomposition structures.

For GCC tests, its practical role is to provide syntactically and semantically plausible declarations so Objective-C++ parsing paths can see dictionary callbacks, function pointers, and CF-style ownership signatures.

## Risks
The declarations do not provide implementations, and the visible surface may be a subset of modern SDK behavior. Callback typing is also sensitive: if dependent types like `CFStringRef` or `CFAllocatorRef` drift, many dictionary declarations become invalid at once.

There is a minor documentation typo in “Applying a funcation,” which does not affect semantics but confirms this is a lightweight compatibility header rather than a polished public SDK source.

## Test/Build Signals
The use of `CF_EXPORT`, opaque refs, callback structs, and predefined callback constants is the main signal that this is meant to emulate Apple-style CoreFoundation headers closely enough for compilation.

Its role as an input to `CFLocale.h` and `CFString.h` makes successful parsing here important for the higher-level stub stack.
