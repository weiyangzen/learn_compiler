# Research: sources/bpf-next/drivers/crypto/ccp/hsti.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/hsti.h`
- Purpose: minimal internal interface for HSTI support.
- Important symbols: exports `psp_security_attr_group` and `psp_init_hsti()`.
- Dependencies/integration: consumed by `sp-pci.c` for sysfs grouping and by `psp-dev.c` during PSP initialization.
- Risks: none in this file beyond relying on `struct psp_device` from included headers.
- Study notes: this header is a thin contract; the real behavior is entirely in `hsti.c`.
