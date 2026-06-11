# Research: sources/binutils-gdb/gdb/aarch64-fbsd-nat.c

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/aarch64-fbsd-nat.c`
Purpose: FreeBSD native target for AArch64, covering ptrace register access, runtime target-description selection, and optionally hardware breakpoint/watchpoint integration via `dbreg`.

Important symbols/configuration:
- `aarch64_fbsd_nat_target` derives from `fbsd_nat_target` or `aarch64_nat_target<fbsd_nat_target>` depending on `HAVE_DBREG`.
- Register IO: `fetch_registers`, `store_registers` call `fetch_register_set` / `store_register_set` for `PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`, and use `NT_ARM_TLS` when `tdep->has_tls()`.
- `read_description()` chooses features at runtime from `have_regset(..., NT_ARM_TLS)`.
- Under `HAVE_DBREG`, debug-register lifecycle methods include `probe_debug_regs`, `post_startup_inferior`, `post_attach`, `low_new_fork`, `low_delete_thread`, `low_prepare_to_resume`, plus stop classification helpers.
- Global/static state: `debug_regs_probed` and `aarch64_debug_pending_threads`.

Dependencies: FreeBSD ptrace and machine reg headers, `fbsd-nat.h`, `inf-ptrace.h`, `aarch64-nat.h` hardware-point helpers, `aarch64-fbsd-tdep.h` regsets, and `aarch64-tdep.h` feature/tdep accessors.

Integration role:
- Bridges FreeBSD kernel register formats into GDB regsets defined in `aarch64-fbsd-tdep.c`.
- Hooks the target into GDB via `INIT_GDB_FILE` and `add_inf_child_target`.
- Synchronizes per-process mirrored debug-register state with per-thread kernel state before resume.

Risks:
- `stopped_by_hw_breakpoint()` checks for `EXCP_WATCHPT_EL0` and then returns `!stopped_by_watchpoint()`, so classification depends on address matching against mirrored watchpoint state; unusual kernel signaling could blur HW breakpoint vs watchpoint reporting.
- `debug_regs_probed` is global, so capability probing is effectively one-shot for the process lifetime.
- The non-`HAVE_DBREG` stub `aarch64_notify_debug_reg_change` uses `gdb_assert(true)`, i.e. it never trips even if miscalled; that hides misuse rather than flagging it.
- Correctness depends on mirroring breakpoint/watchpoint state across forks because the kernel clears child debug registers.

Study notes: the design splits generic AArch64 hw-point bookkeeping into `aarch64-nat.h` helpers and keeps FreeBSD-specific ptrace/register encodings here.
