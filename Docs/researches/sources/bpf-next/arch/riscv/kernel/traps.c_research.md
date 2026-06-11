# Research: sources/bpf-next/arch/riscv/kernel/traps.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/traps.c`
Primary exception/trap handling for RISC-V. It covers synchronous faults, breakpoints, syscalls, software-check/CFI violations, page faults, IRQ entry, BUG validation, and overflow-stack panic handling.

Key flows include `die()`, `do_trap_error()`, macro-generated simple trap handlers, `do_trap_insn_illegal()` with vector first-use recovery, misaligned trap delegation via `handle_misaligned_*`, `handle_break()` bridging kprobes/uprobes/KGDB/BUG/CFI, and `do_trap_ecall_u()` for syscall entry. `handle_user_cfi_violation()` interprets `CSR_TVAL` codes `2` and `3` as forward/backward CFI violations and uses `SEGV_CPERR`.

Integration role is central arch exception dispatch. Risks are high because this code coordinates generic entry/exit accounting, signal delivery, probe machinery, bug handling, and CFI. Study note: breakpoint handling explicitly gives probe handlers first priority before BUG/CFI paths.
