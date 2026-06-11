# Research: sources/binutils-gdb/gdb/nat/aarch64-hw-point.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-hw-point.c`
- Purpose: architecture-generic AArch64 hardware breakpoint/watchpoint bookkeeping: control-register encoding/decoding, alignment/splitting, cached state insertion/removal, and trap-address matching.
- Important symbols/config: global capacities `aarch64_num_bp_regs`/`aarch64_num_wp_regs`, helpers `aarch64_watchpoint_offset/length/type`, `aarch64_align_watchpoint`, `aarch64_handle_breakpoint/watchpoint`, and `aarch64_stopped_data_addresses`.
- Dependencies/integration: uses `aarch64_debug_reg_state` from the header, optional Linux kernel-contiguous-range policy from `aarch64-linux-hw-point.h`, and thread regcache access to distinguish AArch32 vs AArch64 breakpoint alignment.
- Risks/study notes: unaligned watchpoints are emulated by range expansion/splitting, which can cause false positives and ambiguous trap addresses; the comments document this explicitly. State entries are reference-counted, so stale refcounts would leak scarce debug registers.
- Study notes: `addr_orig` is tracked only for watchpoints so stop reporting can map widened/aligned hardware regions back to the user’s original range.
