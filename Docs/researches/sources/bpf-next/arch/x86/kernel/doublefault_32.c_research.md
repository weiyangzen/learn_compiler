# Research: sources/bpf-next/arch/x86/kernel/doublefault_32.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/doublefault_32.c`
Defines 32-bit double-fault TSS/stack setup and the C shim entered after a task gate double fault. Critical pieces are `doublefault_shim()`, per-CPU `doublefault_stack`, `set_df_gdt_entry()`, and `doublefault_init_cpu_tss()`. Dependencies include per-CPU TSS state, GDT/TSS descriptor setup, `asm_exc_double_fault`, and `exc_double_fault()` proper. Integration role is emergency exception handling on x86_32 when normal stack/unwind state is unusable; risks are inability to return safely because original CR3 is not recoverable, plus manual `pt_regs` reconstruction that the unwinder cannot see. Study note: this is highly coupled to x86 task-gate mechanics and per-CPU entry-area layout.
