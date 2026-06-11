# Research: sources/bcc/src/lua/bpf/cdef.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/cdef.lua`
Purpose: central FFI declaration and compatibility layer for eBPF constants, helper IDs, syscall enum gaps, stacktrace metatype support, and runtime reflection helpers.

Important symbols/configuration: declares `struct bpf`, `struct bpf_cmd`, `struct bpf_func_id`, and `struct bpf_stacktrace`. Validates `syscall` BPF support and backfills `S.c.BPF_MAP` / `S.c.BPF_PROG` enums for older ljsyscall versions. Exports helpers `typename`, `isptr`, `isimmconst`, `osversion`, `event_reader`, and `tracepoint_type`.

Dependencies/integration: depends on `ffi`, `bit`, and `syscall`. It is the ABI/constants source for the compiler and runtime helpers.

Risks: hard-fails if ljsyscall lacks BPF syscall support. `tracepoint_type()` parses kernel `format` files into ad hoc FFI struct strings, which is pragmatic but format-dependent.

Study notes: `event_reader()` wraps perf sample frames and optionally casts payloads to a user-supplied FFI type. `isimmconst()` is central to constant-folding decisions in the compiler.
