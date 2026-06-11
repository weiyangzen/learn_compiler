# Research: sources/bpf-next/arch/x86/include/asm/cpu_entry_area.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpu_entry_area.h`
- Purpose: defines the per-CPU entry-area virtual layout used by entry code, stacks, GDT/TSS aliases, and debug-store mappings.
- Important symbols: `struct cpu_entry_area`, x86-64 exception-stack macros `ESTACKS_MEMBERS`, `CEA_ESTACK_*`, `struct cea_exception_stacks`, per-CPU pointers `cpu_entry_area`/`cea_exception_stacks`, `cpu_entry_stack()`.
- Dependencies/integration: consumed by entry/IDT/TSS code and page-table setup; tied to `pgtable_areas.h`, `entry_stack_page`, Intel DS buffers, and confidential-computing VC stacks.
- Risks/study notes: layout/order is architectural and comment-sensitive, especially IST stack ordering and guard-page mapping assumptions.
