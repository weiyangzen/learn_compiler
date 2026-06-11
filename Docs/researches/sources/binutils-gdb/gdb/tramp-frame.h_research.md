# Research: sources/binutils-gdb/gdb/tramp-frame.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tramp-frame.h`
Defines the descriptor format for signal/call trampolines that cannot be identified via symbol/section metadata. `struct tramp_frame` packages `frame_type`, fixed-width masked instruction patterns, an `init` callback to fill a `trad_frame_cache`, an optional `validate` callback that may rewrite the PC, and an optional `prev_arch` hook. This header is the architecture-extension point consumed by `tramp-frame.c` and architecture-specific trampoline tables. The notable ABI constraint is the fixed `insn[48]` array terminated by `TRAMP_SENTINEL_INSN`; authors must ensure `insn_size`, masks, and callback behavior match real machine code exactly.
