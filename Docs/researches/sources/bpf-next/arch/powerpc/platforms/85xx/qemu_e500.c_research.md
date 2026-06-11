# Research: sources/bpf-next/arch/powerpc/platforms/85xx/qemu_e500.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/qemu_e500.c`
- Purpose/role: paravirtualized generic QEMU e500 platform support.
- Key symbols/deps: `qemu_e500_pic_init()` with `MPIC_ENABLE_COREINT`, `qemu_e500_setup_arch()`, `define_machine(qemu_e500)` using `mpic_get_coreint_irq` and `e500_idle`.
- Risks/study notes: intentionally DT-driven but still hardcodes MPIC assumptions; good reference for the minimal virtualized 85xx path.
