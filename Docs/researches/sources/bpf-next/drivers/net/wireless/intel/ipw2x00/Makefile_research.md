# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/Makefile

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/Makefile`
- Purpose: Kbuild rules for the legacy Intel `ipw2x00` directory.
- Key symbols/configuration: builds `ipw2100.o`, `ipw2200.o`, and `libipw.o`; `libipw` is a multi-object composite from transmit, receive, wireless extension, geography, spy, and crypto sources.
- Dependencies/integration: tied directly to the `CONFIG_*` symbols declared in the sibling Kconfig.
- Risks/study notes: the object list shows `libipw` is a standalone shared stack rather than a thin helper, which matches its Kconfig deprecation note.
