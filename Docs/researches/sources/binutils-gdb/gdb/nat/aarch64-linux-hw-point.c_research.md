# Research: sources/binutils-gdb/gdb/nat/aarch64-linux-hw-point.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-linux-hw-point.c`
- Purpose: Linux backend for AArch64 hardware debug registers, including per-thread dirty-bit propagation, ptrace register writes, kernel capability probing, and fallback for old BAS-mask behavior.
- Important symbols/config: `kernel_supports_any_contiguous_range`, `aarch64_notify_debug_reg_change`, `aarch64_linux_set_debug_regs`, `aarch64_linux_get_debug_reg_capacity`, and internal `aarch64_downgrade_regs`.
- Dependencies/integration: depends on Linux LWP management (`for_each_lwp`, `linux_stop_lwp`), ptrace `NT_ARM_HW_WATCH`/`NT_ARM_HW_BREAK`, and per-process `aarch64_debug_reg_state`.
- Risks/study notes: old-kernel fallback is discovered lazily when `PTRACE_SETREGSET` returns `EINVAL`, then cached globally by flipping `kernel_supports_any_contiguous_range` to false. `aarch64_downgrade_regs` widens masks and may merge duplicates, so watchpoint behavior can degrade after the first failed write.
- Study notes: actual hardware register writes are deferred until resume; this file only marks changed slots in thread-local state.
