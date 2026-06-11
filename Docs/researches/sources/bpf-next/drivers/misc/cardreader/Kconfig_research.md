# Research: sources/bpf-next/drivers/misc/cardreader/Kconfig

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/cardreader/Kconfig`
- Purpose: Kconfig options for miscellaneous PCI/USB card-reader controller families.
- Key symbols/config: `MISC_ALCOR_PCI`, `MISC_RTSX_PCI`, and `MISC_RTSX_USB`; PCI variants select `MFD_CORE`, implying a parent controller exposing child functions.
- Dependencies/integration: PCI/USB transport split is explicit; Realtek PCI support covers many chip IDs under one symbol.
- Risks/study notes: this file tells you which families are parent/controller drivers, not the full storage protocol stack.
