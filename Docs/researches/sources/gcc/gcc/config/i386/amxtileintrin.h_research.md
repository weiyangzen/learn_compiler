# Research: sources/gcc/gcc/config/i386/amxtileintrin.h

## Purpose
This header provides the foundational AMX-TILE control and data-movement intrinsics. It covers tile configuration load/store, tile release, generic tile memory load/store, streaming load, and tile zeroing.

## Important APIs/data structures
The inline functions are `_tile_loadconfig`, `_tile_storeconfig`, and `_tile_release`. Macro APIs include `_tile_loadd`, `_tile_stream_loadd`, `_tile_stored`, and `_tile_zero`. The file conditionally enables `amx-tile` and uses GCC builtins `__builtin_ia32_ldtilecfg` and `__builtin_ia32_sttilecfg` for configuration operations.

## Control flow
The header enforces inclusion through `<immintrin.h>`, enables `amx-tile` if needed, defines x86_64-only functions and macros, and finally restores options. Configuration helpers are standard inline functions, while memory-motion helpers use inline assembly because they encode tile-register operands and addressing forms directly.

## Dependencies
Dependencies include the immintrin umbrella, x86_64 tile support, GCC builtins for tile configuration, GNU inline assembly, and assembler support for `tileloadd`, `tileloaddt1`, `tilestored`, `tilezero`, and `tilerelease`.

## Integration points
This is the base layer for the other AMX headers: the arithmetic AMX headers assume tile state exists and that code can load/store/configure tiles through this interface. It integrates with the GCC x86 builtin layer for config instructions and with inline assembly for tile memory operations.

## Risks
Tile configuration is stateful and hardware-specific, so misuse of these low-level APIs can break all higher-level AMX operations. The mix of builtin and inline-assembly lowering also means regressions can show up either in compiler builtin handling or assembler syntax support.

## Test/build signals
Strong signals are successful x86_64 compilation of config, load/store, release, and zero helpers and correct assembly output under pragma-enabled `amx-tile`. End-to-end AMX tests usually depend on this header even when arithmetic comes from other AMX headers.
