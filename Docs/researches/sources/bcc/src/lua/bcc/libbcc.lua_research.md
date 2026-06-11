# Research: sources/bcc/src/lua/bcc/libbcc.lua

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/lua/bcc/libbcc.lua`
- Purpose: LuaJIT FFI declarations for the subset of libbcc/libbpf APIs used by Lua tooling, then dynamic loading of the shared library.
- Important symbols: `ffi.cdef` blocks for BPF maps/programs, module APIs, perf readers, symbol APIs, and USDT APIs; returns `ffi.C` in standalone mode or `ffi.load(...)`.
- Dependencies/config: ABI must match compiled C library exactly; library path comes from `LIBBCC_SO_PATH` or defaults to `"bcc"`.
- Integration role: sole FFI boundary for Lua wrappers.
- Risks: visible declarations lag the C headers in places. Example: `bcc_create_map` signature here omits the `name` parameter present in `libbpf.h`, so Lua cannot safely use newer signature without updating this file.
