# Research: sources/gcc/gcc/config/i386/amxmovrsintrin.h

## Purpose
This header exposes AMX-MOVRS intrinsics for loading tile data with read-shared variants. It wraps `tileloaddrs` and `tileloaddrst1` as low-level macros.

## Important APIs/data structures
The APIs are `_tile_loaddrs` and `_tile_loaddrst1`, backed by `_tile_loaddrs_internal` and `_tile_loaddrst1_internal`. The header conditionally enables `amx-movrs` using pragma push/pop and uses pointer-plus-stride operands in inline assembly.

## Control flow
After inclusion checks, the file enables `amx-movrs` if needed, defines the x86_64-only macros, and restores target options. There is no runtime branching; arguments are embedded directly into the memory operand expression for the tile load instructions.

## Dependencies
It depends on the immintrin umbrella, x86_64 AMX tile support, GNU inline assembly, and the `__PTRDIFF_TYPE__` built-in typedef for stride typing.

## Integration points
Integration is with AMX tile-management code in user programs and with assembler support for `tileloaddrs` and `tileloaddrst1`. The header complements `amxtileintrin.h`, which handles generic tile load/store/configuration.

## Risks
Because the macros synthesize address expressions directly, incorrect stride types or unsupported assembler syntax would fail late. This is also a new ISA surface, so compiler/assembler version skew is a practical risk.

## Test/build signals
Signals include successful x86_64 compilation and assembly of both load forms with pragma-based feature enablement. It is useful to test both constant and variable strides.
