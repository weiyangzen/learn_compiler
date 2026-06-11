# Research: sources/bpf-next/arch/nios2/kernel/kgdb.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/kgdb.c`
Purpose: Nios II KGDB implementation. Key symbols are `dbg_reg_def[]`, `dbg_get_reg()`, `dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_handle_exception()`, `kgdb_breakpoint_c()`, and `arch_kgdb_ops`; it depends on `pt_regs` offsets and trap 30 dispatch. Integration role: debugger register marshalling and breakpoint handling; risk: many registers are hard-coded as unavailable (`offset = -1`) and always serialize as zero.
