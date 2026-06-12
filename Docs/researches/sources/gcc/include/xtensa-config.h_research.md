# Research: sources/gcc/include/xtensa-config.h

## Purpose
This header hardcodes a specific Xtensa target configuration through preprocessor macros that mirror the Xtensa HAL naming scheme. It gives compile-time feature, cache, MMU, debug, and ABI properties for a concrete configuration.

## Important APIs/Data Structures
There are no functions or structs. The interface is the macro set itself: instruction-set features like `XCHAL_HAVE_DENSITY`, `XCHAL_HAVE_DIV32`, `XCHAL_HAVE_WINDOWED`; memory/cache properties like `XCHAL_ICACHE_SIZE`, `XCHAL_DCACHE_LINESIZE`, `XCHAL_DCACHE_IS_WRITEBACK`; debug/MMU properties like `XCHAL_HAVE_MMU`, `XCHAL_DEBUGLEVEL`; and ABI constants `XSHAL_ABI`, `XTHAL_ABI_WINDOWED`, and `XTHAL_ABI_CALL0`.

## Control Flow
There is no runtime flow. Consumers include the header and branch at compile time on the published macros. The file first `#undef`s each macro, then defines its fixed value, ensuring this header is the authoritative source in its inclusion context.

## Dependencies
The header is self-contained aside from the target code that interprets these Xtensa HAL-compatible names.

## Integration Points
This is a contract layer for Xtensa-aware GCC/binutils components that need to know which instructions, ABI mode, cache geometry, or MMU/debug capabilities to assume when generating code or target-specific logic.

## Risks
Because values are frozen at compile time, the header is only correct for the matching Xtensa core configuration. Any mismatch between this file and the actual hardware or runtime environment can produce wrong code generation or broken low-level assumptions. The static nature also makes it unsuitable when the toolchain must support multiple Xtensa variants dynamically.

## Test/Build Signals
The explicit feature matrix is itself a build signal. Tests should confirm that target feature gating, ABI selection, and cache/MMU assumptions in downstream code match the macro values here.
