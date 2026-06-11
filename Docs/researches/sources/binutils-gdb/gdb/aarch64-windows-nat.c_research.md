# Research: sources/binutils-gdb/gdb/aarch64-windows-nat.c

Source group: `group-000274-b2938495464f`
Grouped report: `Docs/researches/groups/group-000274-b2938495464f_research.md`

## `sources/binutils-gdb/gdb/aarch64-windows-nat.c`
- Purpose: Windows-native AArch64 target support for live inferior control. It maps GDB register numbers to Windows `CONTEXT`, handles hardware breakpoint/watchpoint state, and plugs into the generic Windows nat layer.
- Important symbols:
  - `aarch64_windows_per_inferior`: per-process Windows state with `aarch64_debug_reg_state` and context fill/invalidate overrides.
  - `aarch64_windows_nat_target`: target implementation overriding stop/watchpoint queries, context continuation/step, per-register fetch/store, and software-breakpoint classification.
  - `aarch64_mappings[]`: raw register-to-`CONTEXT` offset table for X/V/FPSR/FPCR state.
  - `aarch64_notify_debug_reg_change`: syncs architecture debug-register state into the Windows thread layer.
- Dependencies and integration:
  - Builds on `windows-nat.h` plus generic AArch64 native debug-register support from `aarch64-nat.h`.
  - `INIT_GDB_FILE (aarch64_windows_nat)` initializes hardware breakpoint support, discovers register counts from Windows registry key `CP 4028`, installs the child target, and sets global `windows_process`.
- Risks:
  - Register mapping is a positional table; any mismatch with GDB’s AArch64 register numbering or Windows `CONTEXT` layout breaks fetch/store silently.
  - Hardware breakpoint detection relies on Windows exception metadata shape (`EXCEPTION_BREAKPOINT` plus `NumberParameters`).
  - Watchpoint support is intentionally constrained: `aarch64_num_wp_regs = 1` despite a higher architectural max.
  - PC fixup on software breakpoints is stateful (`stopped_at_software_breakpoint`, `pc_adjusted`) and easy to mishandle across refetches.
- Study notes:
  - Follow `fetch_one_register` and `thread_context_continue` together: one adjusts PC for Windows breakpoint semantics, the other pushes modified context/debug-register state back to the OS.
  - The registry-based breakpoint-count detection is platform-specific capability discovery, not generic architectural logic.
