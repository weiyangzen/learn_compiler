# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_ca.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ca.h`
- Purpose: CA lifecycle declarations.
- Important symbols: `mantis_ca_init`, `mantis_ca_exit`.
- Dependencies: `struct mantis_pci`.
- Integration role: enables core mantis setup/teardown code to optionally add CA support.
- Risks: none in the header.
- Study notes: minimal interface around the larger EN50221 implementation.
