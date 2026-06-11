# Research: sources/bpf-next/drivers/misc/c2port/Makefile

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/c2port/Makefile`
- Purpose: binds Kconfig symbols to build outputs for the C2 subsystem.
- Key symbols/config: `obj-$(CONFIG_C2PORT) += core.o`; `obj-$(CONFIG_C2PORT_DURAMAR_2150) += c2port-duramar2150.o`.
- Dependencies/integration: the board transport is a separate module layered on the common core.
- Risks/study notes: simple but confirms the architecture is “core protocol + hardware-specific frontend”.
