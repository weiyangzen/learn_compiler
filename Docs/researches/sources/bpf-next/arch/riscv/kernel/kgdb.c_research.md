# Research: sources/bpf-next/arch/riscv/kernel/kgdb.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/kgdb.c`
- Purpose: KGDB backend for breakpoint detection, software single-step emulation, GDB register marshalling, and exception integration.
- Important symbols: `get_step_address()`, `do_single_step()`, `undo_single_step()`, `dbg_reg_def[]`, `kgdb_arch_handle_exception()`, `kgdb_riscv_notify()`, `arch_kgdb_ops`.
- Dependencies: instruction decoder helpers, die notifier chain, nofault kernel memory access, icache flushing, generic KGDB core.
- Integration role: lets GDB debug the kernel on RISC-V despite lack of architectural single-step here by planting temporary breakpoints.
- Risks: step-address decoding is instruction-pattern-based and must handle compressed and standard branches/jumps precisely. Only kernel-mode traps are handled.
- Study notes: breakpoint instruction bytes depend on `CONFIG_RISCV_ISA_C`: compressed `c.ebreak` if available, otherwise 32-bit `ebreak`.
