# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/GNUstepBase/GSBlocks.h

## Purpose
This header provides compatibility support for Objective-C blocks in the GNUStep stub environment. It allows headers such as `NSArray.h` and `NSObjCRuntime.h` to declare block types and call them in a way that still parses when native compiler block support is absent or limited.

## Important APIs/Data Structures
The main surface is macro-based: `BLOCK_SCOPE`, `DEFINE_BLOCK_TYPE`, `DEFINE_BLOCK_TYPE_NO_ARGS`, `CALL_BLOCK`, and `CALL_BLOCK_NO_ARGS`. When `__has_feature(blocks)` is true, these map to native block syntax like `typedef retTy(^name)(...)`.

When native block support is unavailable, the macros instead define block-like struct pointer types with an `invoke` function pointer field. The header also conditionally exposes `_Block_copy`, `_Block_release`, `Block_copy`, and `Block_release` for runtime block memory management.

## Control Flow
The core control flow is compile-time feature detection. First, the header branches on native block support; within the fallback path, it further branches on GCC version to pick a variadic-macro form that older compilers can digest.

A second compile-time branch checks `__has_include(<objc/blocks_runtime.h>)` and either includes that runtime header or declares weak-import block runtime functions directly.

## Dependencies
The file is mostly self-contained, defining fallback `__has_feature` and `GCC_VERSION` when needed. It depends on compiler support for macros and, when blocks are used at runtime, on either `<objc/blocks_runtime.h>` or `_Block_copy` / `_Block_release` symbols.

Within this subset, it is imported by `NSArray.h` and `NSObjCRuntime.h` when block-aware APIs are enabled.

## Integration Points
This header is the compatibility bridge that lets higher-level Foundation headers expose block-based APIs without forcing every test configuration to have full native block support. It integrates directly with array enumeration/comparator methods and the `NSComparator` typedef.

For GCC tests, that makes it a useful stress point for Objective-C++ parsing around blocks, typedef macros, conditional feature support, and runtime helper declarations.

## Risks
The fallback struct-based block representation is only an approximation intended for compatibility, not a full semantic replacement for native blocks. Code that assumes native block semantics beyond declaration parsing could behave differently.

Because the header is highly conditional, differences in compiler feature macros or include availability can substantially change the visible API shapes in downstream headers.

## Test/Build Signals
The strong signals are the `DEFINE_BLOCK_TYPE` macros and the `__has_feature(blocks)` branch. The `__has_include` check for `<objc/blocks_runtime.h>` is another important build signal because it controls whether runtime symbols come from a header or local declarations.

Its use by `NSArray.h` confirms that it is part of the modern Objective-C feature emulation layer in this subset.
