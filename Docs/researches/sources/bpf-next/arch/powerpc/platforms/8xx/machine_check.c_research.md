# Research: sources/bpf-next/arch/powerpc/platforms/8xx/machine_check.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/machine_check.c`
- Purpose/role: minimal 8xx machine-check handler.
- Key symbols/deps: `machine_check_8xx()`, `regs->msr`, `regs->nip`, `regs->dar`, optional `bad_page_fault(regs, SIGBUS)` under `CONFIG_PCI`.
- Risks/study notes: PCI builds special-case machine checks into SIGBUS delivery, which the comment itself calls a wart.
