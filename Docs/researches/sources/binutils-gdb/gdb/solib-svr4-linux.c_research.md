# Research: sources/binutils-gdb/gdb/solib-svr4-linux.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-svr4-linux.c`
- Purpose: Linux-specific SVR4 shared-library ABI glue supplying `link_map_offsets` layouts for ILP32 and LP64 runtimes.
- Defines two concrete classes, `linux_ilp32_svr4_solib_ops` and `linux_lp64_svr4_solib_ops`, both derived from `svr4_solib_ops`.
- `fetch_link_map_offsets` for each class initializes a static `link_map_offsets` singleton describing `r_debug` and `link_map` field offsets/sizes in the target ABI.
- ILP32 layout uses 4-byte fields and a 20-byte `link_map_size`; LP64 layout uses 8-byte pointer fields and a 40-byte `link_map_size`.
- Factories `make_linux_ilp32_svr4_solib_ops` and `make_linux_lp64_svr4_solib_ops` provide construction entry points.
- Integration role: generic SVR4 solib code depends on these offsets to read runtime linker structures correctly from target memory.
- Risks: the offsets are hard-coded ABI assumptions; if a Linux runtime linker deviates, solib discovery fails at a very low level.
- Study note: this file is small but ABI-critical, because incorrect offsets silently poison all higher-level solib operations.
