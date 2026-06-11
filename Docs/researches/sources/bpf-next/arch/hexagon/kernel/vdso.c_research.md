# Research: sources/bpf-next/arch/hexagon/kernel/vdso.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vdso.c`
Purpose: create and map a one-page vDSO containing the signal trampoline. Key items: `vdso_init()` allocates a page, zeroes it, copies two trampoline words from `__rt_sigtramp_template`, and unmaps temporary kernel mapping; `arch_setup_additional_pages()` installs it as a special mapping and saves its base in `mm->context.vdso`; `arch_vma_name()` identifies the VMA. Dependencies/integration: used by signal delivery. Risks/study: only one vDSO feature exists; mapping is `VM_MAYWRITE` solely to support debugger COW breakpoints.
