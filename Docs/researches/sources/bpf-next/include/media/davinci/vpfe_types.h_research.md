# Research: sources/bpf-next/include/media/davinci/vpfe_types.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/davinci/vpfe_types.h`
Purpose: minimal platform-data types for TI DaVinci VPFE capture interface wiring. Important symbols: `enum vpfe_pin_pol`, `enum vpfe_hw_if_type`, and `struct vpfe_hw_if_param`. Dependencies: only visible in-kernel (`#ifdef __KERNEL__`), likely consumed by board/platform code and VPFE host driver. Risks/study notes: this is legacy platform-data, so correctness depends on matching external wiring and bus type/polarity rather than runtime discoverability.
