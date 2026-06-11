# Research: sources/bpf-next/arch/mips/sibyte/bcm1480/Makefile

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/bcm1480/Makefile`
- Purpose: build manifest for BCM1480-family SoC support.
- Key symbols/configuration: always builds `setup.o irq.o time.o`; `smp.o` depends on `CONFIG_SMP`.
- Dependencies/integration: indicates setup/IRQ/time are the always-on core, with SMP layered on top.
- Risks/study notes: none.
