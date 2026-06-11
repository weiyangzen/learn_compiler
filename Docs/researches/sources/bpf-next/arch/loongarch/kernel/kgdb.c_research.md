# Research: sources/bpf-next/arch/loongarch/kernel/kgdb.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/kgdb.c`
Purpose: KGDB register access, breakpoint handling, single-step emulation, and hardware-breakpoint integration. Important symbols are `dbg_reg_def`, `dbg_get_reg`/`dbg_set_reg`, `kgdb_breakpoint_handler`, `kgdb_arch_handle_exception`, `do_single_step`/`undo_single_step`, hardware breakpoint bookkeeping in `breakinfo[]`, and `arch_kgdb_ops`. Dependencies include ptrace-like pt_regs layout, FPU save/restore helpers, instruction decoding/simulation ideas duplicated from branch logic, die notifier registration, and perf hw-breakpoint APIs. Integration role: architecture-specific debugger backend supporting software breakpoints plus optional hardware watch/breakpoints. Risks/study notes: single-step works by patching the next instruction with a break and restoring it later, so concurrent text modification is hazardous; several paths directly manipulate `csr_prmd` PWE and per-CPU breakpoint slots.
