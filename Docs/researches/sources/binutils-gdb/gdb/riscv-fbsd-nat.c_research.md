# Research: sources/binutils-gdb/gdb/riscv-fbsd-nat.c

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/riscv-fbsd-nat.c`
- Purpose: native ptrace-backed register access layer for FreeBSD/RISC-V inferiors.
- Important symbols: `riscv_fbsd_nat_target` overrides `fetch_registers` and `store_registers`; general and FP register transfers delegate to templated `fetch_register_set`/`store_register_set` with `PT_GETREGS`/`PT_SETREGS` and `PT_GETFPREGS`/`PT_SETFPREGS`. `RISCV_ZERO_REGNUM` is always supplied as zero on fetch.
- Dependencies/configuration: depends on FreeBSD kernel interfaces from `<sys/ptrace.h>` and `<machine/reg.h>`, plus regset definitions exposed by `riscv-fbsd-tdep.h`.
- Integration role: installs a FreeBSD inferior child target in `INIT_GDB_FILE`, letting generic GDB register-cache logic talk to native FreeBSD RISC-V processes through architecture-specific regsets.
- Risks/study notes: zero register handling is asymmetric by design: it is synthesized on fetch and never meaningfully stored. Correctness depends on the FreeBSD `struct reg`/`struct fpreg` layouts matching the regset maps in the tdep file.
