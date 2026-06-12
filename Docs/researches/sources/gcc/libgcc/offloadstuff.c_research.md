# Research: sources/gcc/libgcc/offloadstuff.c

## Purpose
Defines the small linker-visible objects that delimit and expose GCC offloading tables. It creates start/end markers for offloaded function, indirect-function, and variable tables and, in one mode, publishes a compact master table describing those ranges.

## Important APIs/data structures
- Section names: `.gnu.offload_funcs`, `.gnu.offload_ind_funcs`, `.gnu.offload_vars`.
- Symbols: `__offload_func_table`, `__offload_var_table`, `__offload_ind_func_table`, corresponding `_end` markers, and `__OFFLOAD_TABLE__`.
- Build-control macros: `CRT_BEGIN`, `CRT_END`, `CRT_TABLE`, `ENABLE_OFFLOADING`, `HAVE_GAS_HIDDEN`.

## Control flow
The source is entirely compile-time selected. In `CRT_BEGIN` mode it emits zero-length arrays at the start of the relevant sections. In `CRT_END` mode it emits zero-length end markers in the same sections. In `CRT_TABLE` mode it declares those markers as externals and builds `__OFFLOAD_TABLE__` as pairs of start/end addresses. Any other mode is rejected with `#error`.

## Dependencies
- GCC target headers: `auto-host.h`, `tconfig.h`, `tsystem.h`, `coretypes.h`, `tm.h`, `libgcc_tm.h`.
- Hidden-symbol and offloading-enable macros from target configuration.

## Integration points
- Linked into CRT/offloading support objects so the runtime or plugins can discover offload registration tables.
- Depends on linker section ordering to place begin/end sentinels correctly.

## Risks
- Section-name or symbol-name mismatches would break offload discovery.
- The file intentionally includes more target configuration than ideal, noted by its own `FIXME`.

## Test/build signals
- Build signal is successful compilation under exactly one of `CRT_BEGIN`, `CRT_END`, or `CRT_TABLE`.
- Link-time signal is presence of the expected hidden section markers and `__OFFLOAD_TABLE__` in offloading-enabled builds.
