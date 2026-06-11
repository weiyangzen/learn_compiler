# Research: sources/binutils-gdb/gdb/loongarch-linux-nat.c

Source group: `group-000325-e4fda0afd030`
Grouped report: `Docs/researches/groups/group-000325-e4fda0afd030_research.md`

## `sources/binutils-gdb/gdb/loongarch-linux-nat.c`
- Purpose: LoongArch-specific native GNU/Linux backend additions: register transfer via `ptrace` regsets, hardware breakpoint/watchpoint management, and per-process debug-register state tracking.
- Important symbols/config:
  - Per-process state: `loongarch_debug_process_state`, `loongarch_get_debug_reg_state`, `loongarch_remove_debug_reg_state`.
  - Target class: `loongarch_linux_nat_target`, extending `linux_nat_trad_target`.
  - Register fetch/store helpers by regset: `fetch/store_gregs_from_thread`, `fetch/store_fpregs_from_thread`, `fetch/store_lsxregs_from_thread`, `fetch/store_lasxregs_from_thread`, `fetch/store_lbt_to/from_thread`.
  - Debug-point methods: `can_use_hw_breakpoint`, `region_ok_for_hw_watchpoint`, `insert/remove_watchpoint`, `insert/remove_hw_breakpoint`, `stopped_by_watchpoint`, `stopped_data_addresses`.
  - Lifecycle hooks: `post_startup_inferior`, `post_attach`, `low_new_fork`, `low_forget_process`.
  - libthread_db wrappers: `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`.
- Dependencies/integration:
  - Uses Linux `ptrace(PTRACE_{GET,SET}REGSET)` with NT note types `NT_PRSTATUS`, `NT_FPREGSET`, `NT_LARCH_LSX`, `NT_LARCH_LASX`, `NT_LARCH_LBT`.
  - Integrates with LoongArch common/native helpers from `nat/loongarch-*.h` for regset layouts and hardware debug register manipulation.
  - Registered as the active Linux native child target in `INIT_GDB_FILE`.
- Risks:
  - Optional ISA extensions (LSX/LASX/LBT) are treated as kernel-dependent; `EINVAL` means “unsupported”, silently skipping those regsets.
  - Hardware watchpoint capacity is approximated in `can_use_hw_breakpoint`; overlap-sharing is delegated to lower helpers rather than modeled precisely here.
  - Debug-register state is stored per PID globally, not per inferior; lifecycle cleanup must be correct across attach/fork/forget paths.
  - `register_u_offset` only covers GPRs and PC, so legacy u-area style access is intentionally narrow.
- Study notes:
  - The file is mostly a glue layer: ptrace-regset plumbing plus delegation to LoongArch nat helpers for debug hardware semantics.
  - The key design choice is mirroring hardware debug state in GDB per process so fork inheritance and removal bookkeeping stay consistent.
