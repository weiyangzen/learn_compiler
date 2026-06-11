# Research: sources/bpf-next/include/linux/ahci-remap.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/ahci-remap.h`
- Purpose: small constant/helper header for AHCI remapped-device capability regions.
- Important symbols/configuration: VSCAP/remap capability offsets, device class-code base, fixed remap window size/count, inline `ahci_remap_dcc(i)` and `ahci_remap_base(i)`.
- Dependencies/integration: only uses size macros.
- Risks: helpers assume `i` is within `AHCI_MAX_REMAP`; no bounds checking.
- Study notes: pure address math/header constants, likely consumed by Intel remapping support.
