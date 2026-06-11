# Research: sources/bpf-next/arch/openrisc/mm/fault.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/mm/fault.c`
- Purpose: main page fault handler, including vmalloc fault synchronization and kernel fault fixup.
- Important symbols: `current_pgd[NR_CPUS]`, `do_page_fault()`.
- Dependencies/integration: works with assembly fault entry, generic VM fault engine, `current_pgd` maintained by `switch_mm`, and exception tables.
- Risks/study notes: vmalloc synchronization is hand-coded for current page-table shape; comment admits historical bugs. The IRQ re-enable test `if (regs->sr && (SPR_SR_IEE | SPR_SR_TEE))` looks wrong as a bit test because `&&` collapses to boolean truthiness.
