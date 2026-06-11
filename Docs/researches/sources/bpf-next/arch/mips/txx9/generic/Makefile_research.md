# Research: sources/bpf-next/arch/mips/txx9/generic/Makefile

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/generic/Makefile`
- Purpose/integration: builds shared TXx9 platform code plus SoC-specific setup/IRQ files and optional Super I/O support.
- Key symbols/deps: `setup.o` always, `pci.o` under `CONFIG_PCI`, `mem_tx4927.o` shared by both TX4927/TX4938, and `smsc_fdc37m81x.o` for FPCIB0.
- Study notes: the split shows which facilities are common versus per-SoC.
