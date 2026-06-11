# Research: sources/bcc/src/lua/bpf/proto.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/proto.lua`
Purpose: protocol/type description layer for packet structs, `pt_regs`, dissector chaining, and named protocol constants used by the compiler.

Important symbols/configuration: FFI declares `sk_buff`, ethernet/IP/TCP/UDP/etc. structs, plus arch-specific `pt_regs` mapping for `x64`. `M.type()` creates typed dissector descriptors with `source` metadata. Metatypes implement chained access like `eth.ip.udp.data`, using helpers `next_offset`, `next_skip`, and `skip_eth`. `M.c` exports ethertype/IP constants.

Dependencies/integration: depends on `ffi` and `syscall`. Used by `bpf.lua` to seed the compile environment (`pkt`, `eth`, `proto.*`) and by builtins/load logic to know pointer provenance.

Risks: structure layouts are hand-declared and architecture-sensitive. `pt_regs` support is effectively x64-only here; non-x64 falls back to an empty struct.

Study notes: the important concept is that dissector objects carry both C type and effective packet offset/source metadata. Accessing a field may mean “load now” or “advance parser offset” depending on metatype method.
