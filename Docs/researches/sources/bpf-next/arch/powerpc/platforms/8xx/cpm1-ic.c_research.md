# Research: sources/bpf-next/arch/powerpc/platforms/8xx/cpm1-ic.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/cpm1-ic.c`
- Purpose/role: platform driver implementing the CPM1 interrupt controller as an irq_domain with a chained parent IRQ, plus a trivial CPM error IRQ handler.
- Key symbols/deps: `struct cpm_pic_data`, `cpm_pic_probe()`, `cpm_get_irq()`, `cpm_cascade()`, register fields `cpic_cicr/cimr/cisr/civr`, drivers `cpm_pic_driver` and `cpm_error_driver`.
- Risks/study notes: interrupt-vector extraction depends on CPM-specific register semantics; the cascade path does not visibly guard against invalid/spurious results before `generic_handle_irq()`.
