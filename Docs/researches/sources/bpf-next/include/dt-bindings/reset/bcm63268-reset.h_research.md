# Research: sources/bpf-next/include/dt-bindings/reset/bcm63268-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/bcm63268-reset.h`
Purpose: BCM63268 reset-line IDs plus terminal reset source bits. Important symbols: SPI/IPSEC/EPHY/SAR/USB/PCM/PCIe/WLAN/GPHY resets and `TRST_SW/HW/POR`. Dependencies: none. Integration: DTS reset-controller consumers use these IDs. Risks/study: final `TRST_*` entries are semantically different from block resets and likely represent reset cause/control bits.
