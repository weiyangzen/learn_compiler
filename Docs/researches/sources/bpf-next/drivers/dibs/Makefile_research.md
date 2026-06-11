# Research: sources/bpf-next/drivers/dibs/Makefile

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dibs/Makefile`
- Purpose: wires the DIBS objects into Kbuild.
- Key symbols/config: `dibs_main.o` is always part of `dibs.o`; `dibs_loopback.o` is appended only when `CONFIG_DIBS_LO=y`.
- Dependencies/integration: `obj-$(CONFIG_DIBS) += dibs.o` makes the whole class conditional on the Kconfig symbol.
- Risks/study notes: build structure shows loopback is not standalone; it extends the core class module.
