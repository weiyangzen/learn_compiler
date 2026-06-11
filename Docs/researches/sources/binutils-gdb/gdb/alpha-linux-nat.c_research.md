# Research: sources/binutils-gdb/gdb/alpha-linux-nat.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/alpha-linux-nat.c`
- Purpose: native Alpha GNU/Linux low-level target glue for ptrace-era register access, bridging GDB regcache with Linux native register slots and `linux_nat_trad_target`.
- Important symbols: `alpha_linux_nat_target::register_u_offset` maps GDB regnums to Alpha/Linux ptrace offsets; `supply_gregset` / `fill_gregset` and `supply_fpregset` / `fill_fpregset` adapt raw kernel greg/fpreg layouts to Alpha helpers; `ALPHA_UNIQUE_PTRACE_ADDR` hardcodes the ptrace slot for the PAL `UNIQUE` register.
- Dependencies: relies on `alpha_supply_int_regs`, `alpha_fill_int_regs`, `alpha_supply_fp_regs`, `alpha_fill_fp_regs` from Alpha common tdep; `gdbarch_pc_regnum`, `gdbarch_fp0_regnum`; Linux nat framework in `linux-nat-trad.h`; Alpha ptrace constants `PC`, `GPR_BASE`, `FPR_BASE`.
- Integration role: installs itself via `INIT_GDB_FILE`, assigns global `linux_target`, and registers an inferior child target for native Linux Alpha sessions.
- Risks: slot assumptions are ABI/kernel-layout sensitive; comments say PC is slot 32 and UNIQUE slot 33, but `register_u_offset` uses symbolic ptrace constants for PC and raw arithmetic elsewhere, so mismatches would break register fetch/store silently.
- Study notes: this file is intentionally thin; most semantics live in `alpha-tdep.c` helpers and Linux nat base classes.
