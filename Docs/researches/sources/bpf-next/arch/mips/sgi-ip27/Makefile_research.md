# Research: sources/bpf-next/arch/mips/sgi-ip27/Makefile

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/Makefile`
- Purpose: build manifest for SGI IP27 support.
- Key symbols/configuration: always builds core platform, NUMA, interrupt, timer, reset, NMI, and Xtalk files; `ip27-console.o` depends on `CONFIG_EARLY_PRINTK`, `ip27-smp.o` on `CONFIG_SMP`.
- Dependencies/integration: highlights that KL config, NUMA memory, and Xtalk are all first-class parts of IP27 bring-up.
- Risks/study notes: none beyond normal build selection; it is a concise map of the subsystem split.
