# Research: sources/binutils-gdb/gdb/s390-linux-nat.c

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/s390-linux-nat.c`
- Purpose: native GNU/Linux backend for s390/s390x. Handles ptrace-based register access, regset probing, PER-based hardware watchpoints/breakpoints, target description selection, auxv parsing, and per-thread/process debug state.
- Important symbols/configuration:
  - `arch_lwp_info`: per-thread flag `per_info_changed`.
  - Regset capability flags: `have_regset_last_break`, `have_regset_system_call`, `have_regset_tdb`, `have_regset_vxrs`, `have_regset_gs`.
  - 32-on-64 register compatibility: `s390_64_regmap_gregset`, `s390_64_gregset`, `supply_gregset`, `fill_gregset`.
  - Ptrace helpers: `fetch_regs`, `store_regs`, `fetch_fpregs`, `store_fpregs`, `fetch_regset`, `store_regset`, `check_regset`.
  - PER hardware debug state: `watch_area`, `s390_debug_reg_state`, `s390_process_info`, `low_prepare_to_resume`, `stopped_by_watchpoint`.
  - Target class: `s390_linux_nat_target`.
- Dependencies/integration:
  - Extends `linux_nat_target`.
  - Shares regset definitions and target descriptions from `s390-linux-tdep.[ch]`.
  - Uses Linux ptrace interfaces including `PTRACE_GETREGSET`, `PTRACE_PEEKUSR_AREA`, and S390-specific PER structures from kernel headers.
  - Uses Linux HWCAP and regset probing to choose the target description at runtime.
- Risks:
  - Hardware watchpoint/breakpoint support is process-global state tracked manually; bugs in add/remove bookkeeping can desynchronize PER programming.
  - `remove_hw_breakpoint` loop condition is visibly suspicious: `for (ix = 0; state->break_areas.size (); ix++)` does not compare `ix` to size, so termination depends on early return and could read out of bounds.
  - Regset availability is global static state, so assumptions rely on current inferior/host context being stable.
  - PER handling disables hardware breakpoints while single-stepping; behavior depends on subtle kernel interactions.
- Study notes:
  - The core architectural trick is mapping GDB watchpoints/breakpoints onto S390 PER ranges rather than discrete debug registers.
  - Runtime target-description selection is capability-driven, combining ptrace regset support and HWCAP feature bits.
