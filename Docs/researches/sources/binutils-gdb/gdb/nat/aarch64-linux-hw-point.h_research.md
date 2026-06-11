# Research: sources/binutils-gdb/gdb/nat/aarch64-linux-hw-point.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-linux-hw-point.h`
- Purpose: Linux-specific declarations and dirty-bit machinery for AArch64 hardware debug registers.
- Important symbols/config: `AARCH64_DEBUG_NUM_SLOTS`, `AARCH64_DEBUG_ARCH`, `dr_changed_t`, `DR_MARK_*`/`DR_HAS_CHANGED` macros, and `struct arch_lwp_info`.
- Dependencies/integration: bridges generic debug-register state with Linux per-LWP bookkeeping; used by `aarch64-linux.c` resume/new-thread hooks.
- Risks/study notes: `DR_MARK_ALL_CHANGED` assumes the dirty-bit type is wide enough for the hardware slot count, and asserts accordingly. `kernel_supports_any_contiguous_range` is global process state, so it reflects host-kernel behavior, not per-inferior variation.
