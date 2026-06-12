# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/Foundation/NSArray.h

## Purpose
This header provides the GNUStep Foundation declaration surface for `NSArray` and `NSMutableArray` used by GCC tests. It is a compatibility-oriented but fairly rich API stub that covers collection creation, indexed access, searching, sorting, enumeration, key-value coding hooks, and block-based operations.

## Important APIs/Data Structures
The main classes are `NSArray<ElementT>` and `NSMutableArray<ElementT>`, expressed with lightweight-generic compatibility macros from `NSObjCRuntime.h`. Important related types include `NSBinarySearchingOptions`, `NSEnumerationOptions`, `NSSortOptions`, and block typedefs such as `GSEnumeratorBlock` and `GSPredicateBlock` when `__BLOCKS__` is enabled.

The interface includes creation methods like `+array`, `+arrayWithObjects:`, and `-initWithObjects:count:`; accessors like `-count`, `-objectAtIndex:`, `-firstObject`, and `-lastObject`; enumeration methods returning `NSEnumerator`; sorting and searching methods including comparator-based and binary-search variants; and subscripting support through `-objectAtIndexedSubscript:`.

## Control Flow
The file is declaration-only, but its API surface implies several usage flows. Arrays are created, queried for size and contents, enumerated either traditionally or with blocks, optionally sorted or searched, and in the mutable subclass further updated through insertion, removal, and replacement methods.

Compile-time flow is also important: block-based methods exist only when both the emulated OS version and `__BLOCKS__` support allow them, and some APIs are hidden behind `OS_API_VERSION` guards.

## Dependencies
`NSArray.h` imports `GSVersionMacros.h`, `NSObject.h`, `NSRange.h`, `NSEnumerator.h`, and conditionally `GSBlocks.h`. It forward-declares related classes such as `NSString`, `NSURL`, and `NSIndexSet`, and later imports `../GNUstepBase/NSArray+GNUstepBase.h`.

Within this subset, it depends on the local Foundation root object, range, enumeration, and block-compatibility infrastructure. It is also the target selected by the `F-NSArray.h` wrapper.

## Integration Points
This header sits at the center of the Foundation side of the stub set. It integrates object ownership protocols, fast enumeration, block support, range handling, string conversion helpers, and subscripting semantics expected by Objective-C and Objective-C++ code.

For the GCC testsuite, it is especially useful because it exposes modern-looking Objective-C constructs such as lightweight generics, fast enumeration, blocks, and indexed subscripting, all of which are relevant to front-end parsing and semantic analysis.

## Risks
The header is broad and includes imports of extension category headers outside the listed subset, which means the complete declaration surface is not fully visible here. Some APIs are only conditionally present, so tests must match their configured `OS_API_VERSION` and block support assumptions.

Because this is a stub layer, runtime behavior is not guaranteed by the header itself. Parsing fidelity is the main goal, not full Foundation compatibility.

## Test/Build Signals
Key signals include the generic class macros, `NSFastEnumeration` conformance, block-based enumeration methods, and `objectAtIndexedSubscript:` for compiler-driven subscripting syntax. The conditional imports and version checks show that the header is designed to emulate evolving Apple API surfaces.

Its use through `F-NSArray.h` makes it one of the main Foundation compatibility headers for shared Objective-C and Objective-C++ tests.
