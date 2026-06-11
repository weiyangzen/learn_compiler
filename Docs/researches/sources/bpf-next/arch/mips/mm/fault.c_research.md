# Research: sources/bpf-next/arch/mips/mm/fault.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/fault.c`
- Purpose: main MIPS page-fault handler.
- Important symbols: `__do_page_fault()`, `do_page_fault()`, `show_unhandled_signals`, VMALLOC/module fault special cases, `no_context`/`bad_area` handling.
- Dependencies/integration: interacts with kprobes, perf, generic VM fault handling, MIPS RI/XI execute/read checks, `fixup_exception()`, and low-level per-CPU PGD synchronization on 32-bit vmalloc faults.
- Risks: mixes user/kernel fault policy, vmalloc synchronization, and architecture-specific RI/XI rules. Kernel faults fall back to extable recovery or `die()`.
- Study notes: the 32-bit `vmalloc_fault` path mirrors top-level kernel page tables without taking locks.
