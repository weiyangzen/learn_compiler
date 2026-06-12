# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/Foundation/NSObjCRuntime.h

## Purpose
This header is the central Objective-C runtime and portability layer for the local Foundation stubs. It defines common scalar types such as `NSInteger`, `NSUInteger`, and `CGFloat`, compatibility macros for enums, nullability, generics, ARC availability, block comparators, and a set of runtime conversion/logging function declarations.

## Important APIs/Data Structures
Important typedefs include `NSInteger`, `NSUInteger`, `CGFloat`, `NSEnumerationOptions`, `NSSortOptions`, and `NSComparisonResult`. The macro surface is extensive: `NS_ENUM`, `NS_OPTIONS`, `NS_ASSUME_NONNULL_BEGIN/END`, `GS_GENERIC_CLASS`, `GS_GENERIC_TYPE`, `NS_DESIGNATED_INITIALIZER`, and `NS_AUTOMATED_REFCOUNT_UNAVAILABLE`.

Function declarations connect Objective-C runtime concepts to Foundation strings: `NSSelectorFromString`, `NSStringFromSelector`, `NSClassFromString`, `NSStringFromClass`, `NSGetSizeAndAlignment`, `NSLog`, and `NSLogv`. Under block support, `NSComparator` is declared with `DEFINE_BLOCK_TYPE`.

## Control Flow
The header’s logic is mostly compile-time feature negotiation. It first normalizes platform quirks and typedef sizes, then branches on compiler support for fixed enums, nullability, `instancetype`, generics, and blocks to define compatible macros.

Later sections expose runtime conversion functions and compatibility no-op availability macros so downstream headers can use modern Objective-C declaration styles without requiring one specific compiler environment.

## Dependencies
`NSObjCRuntime.h` imports `GSVersionMacros.h`, `GSConfig.h`, `GNUstep.h`, and conditionally `GSBlocks.h`, plus standard C headers. It also imports `../GNUstepBase/GSObjCRuntime.h`, which is outside the listed subset but clearly part of the broader GNUstep runtime layer.

Within this subset, nearly every Foundation header depends on this file directly or indirectly for scalar types, macro compatibility, and enum support.

## Integration Points
This is the glue between GNUstep configuration, Objective-C runtime conventions, and higher-level Foundation APIs. It enables lightweight generics used in `NSArray` and `NSEnumerator`, defines `CGFloat` used in `NSGeometry`, and exports logging and selector/class conversion functions used throughout Foundation code.

For GCC tests, it is especially valuable because it concentrates many front-end-sensitive language features in one place: fixed enums, blocks, attributes, ARC gating, generics, and nullability all intersect here.

## Risks
Because this header is macro-dense, small compatibility mistakes can cascade across the whole Foundation stub set. It also imports extra runtime support files outside the listed subset, so the complete environment depends on more than what is visible here.

The header intentionally approximates Apple SDK patterns, but subtle differences in enum expansion or attribute availability can change diagnostics or parsing behavior between compilers.

## Test/Build Signals
The strongest signals are the `NS_ENUM`/`NS_OPTIONS` machinery, `GS_GENERIC_CLASS`, `NS_AUTOMATED_REFCOUNT_UNAVAILABLE`, and the exported runtime-string conversion APIs. These are all common flashpoints for Objective-C++ parsing compatibility.

If this header parses correctly, most of the higher-level Foundation stubs have the macro and type substrate they need.
