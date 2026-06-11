# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800pci.h

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800pci.h`
- Purpose: minimal PCI-specific constants for firmware naming and firmware upload base address.
- Important symbols: `FIRMWARE_RT2860`, `FIRMWARE_RT3290`, `FIRMWARE_IMAGE_BASE`.
- Dependencies: used by `rt2800pci.c` firmware selection and upload logic.
- Integration role: isolates small PCI-only hardware constants from the generic/shared headers.
- Risks: wrong `FIRMWARE_IMAGE_BASE` would break device boot in a way that only surfaces during firmware load.
- Study notes: the existence of a separate `rt3290.bin` is one of the few PCI-specific firmware distinctions in this subset.
