# Research: sources/bpf-next/include/linux/platform_data/mmc-pxamci.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mmc-pxamci.h`
Purpose: PXA MCI platform data. Key symbols: `struct pxamci_platform_data` with OCR mask, detect delay, init/get_ro/setpower/exit callbacks, RO inversion flag, and `pxa*_set_mci*_info()` helpers. Integration role is board-level provisioning of slot callbacks and optional extra properties. Risks/study: delayed detect after IRQ is an explicit debouncing/timing parameter.
