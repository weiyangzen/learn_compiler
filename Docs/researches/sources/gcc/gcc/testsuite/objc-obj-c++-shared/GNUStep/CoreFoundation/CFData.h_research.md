# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/CoreFoundation/CFData.h

## Purpose
This header provides the local CoreFoundation `CFData` declaration surface used by tests. It models immutable and mutable byte-buffer APIs so code can reference `CFDataRef` and related functions without importing the host SDK.

## Important APIs/Data Structures
The opaque types are `CFDataRef` and `CFMutableDataRef`, both based on `struct __CFData`. Important creation functions include `CFDataCreate`, `CFDataCreateCopy`, `CFDataCreateWithBytesNoCopy`, `CFDataCreateMutable`, and `CFDataCreateMutableCopy`.

Inspection and mutation functions form the rest of the surface: `CFDataGetBytePtr`, `CFDataGetBytes`, `CFDataGetLength`, `CFDataGetMutableBytePtr`, `CFDataAppendBytes`, `CFDataDeleteBytes`, `CFDataReplaceBytes`, `CFDataIncreaseLength`, and `CFDataSetLength`. `CFDataGetTypeID` exposes the runtime type identifier.

## Control Flow
The header is structured in the natural lifecycle order for data objects: create immutable data, inspect it, obtain a type ID, create mutable data, access mutable storage, and then mutate content or size.

There is no executable control flow, but the sequence communicates the intended use pattern and keeps the API groups aligned with Apple CoreFoundation conventions.

## Dependencies
`CFData.h` includes `CFBase.h`, inheriting scalar types, ranges, allocators, and export macros. It is a direct dependency of `CFCharacterSet.h` and `CFString.h`, both of which accept or return `CFDataRef`.

No Foundation headers are involved directly; this remains within the CoreFoundation stub layer.

## Integration Points
This file integrates with string APIs through external-representation conversion functions and with character sets through bitmap representations. In tests, it mainly serves as a declaration provider so parser and type-checker paths involving `CFDataRef` can be exercised.

Its immutable/mutable split also matches the style used in `CFArray.h` and `CFDictionary.h`, keeping the stub family internally consistent.

## Risks
The file contains no implementations, so any test that links against these functions needs external support. The declarations also model only the API shape visible here; modern SDK additions or nuanced ownership semantics are not represented.

As with the other stubs, divergence from actual platform headers is acceptable for parsing-focused tests but could limit fidelity for broader integration cases.

## Test/Build Signals
The main signal is that the file follows standard CoreFoundation naming and grouping conventions and exports both immutable and mutable interfaces. It is clearly intended as a compatibility declaration layer.

Its inclusion by other stub headers, especially `CFString.h`, is the key build-time integration signal within this subset.
