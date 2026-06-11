# Research: sources/bcc/src/lua/bpf/builtins.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/builtins.lua`
Purpose: maps selected Lua/FFI/library functions to eBPF instruction sequences or helper calls.

Important symbols/configuration: `builtins` maps bit ops to ALU mnemonics and implements compiler intrinsics for `ntoh`/`hton`, `xadd`, `probe_read`, `ffi.cast`, `ffi.new`, `ffi.copy`, `print` (`trace_printk`), perf submission, stack ID lookup, skb byte loads, `comm`, math log helpers, and helper-call wrappers (`cpu`, `rand`, `time`, `pid_tgid`, `uid_gid`). `width_type()` and `sizeofattr()` support type reflection.

Dependencies/integration: used by `bpf.lua` during CALL lowering. Depends on LuaJIT `ffi`, `bit`, and `bpf.cdef`.

Risks: many builtins assume specific pointer provenance (`ptr_to_probe`, stack-backed buffers, map-backed pointers). Several branches are intentionally unsupported and throw `NYI`. The custom `print` semantics differ from normal Lua `print`, which can surprise readers.

Study notes: this file effectively defines the language surface area of compilable Lua. If a Lua function call compiles successfully, it is usually because it is recognized here or reduced earlier into an ALU operation.
