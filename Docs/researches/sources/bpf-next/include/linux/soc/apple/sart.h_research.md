# Research: sources/bpf-next/include/linux/soc/apple/sart.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/apple/sart.h`
- Purpose: API for Apple SART DMA allowlist management.
- Important symbols: `devm_apple_sart_get()`, `apple_sart_add_allowed_region()`, `apple_sart_remove_allowed_region()`.
- Dependencies/integration: client drivers fetch the SART via device-tree `apple,sart` linkage, then explicitly whitelist DMA physical regions before use.
- Risks/study notes: removal requires the exact same `paddr` and `size` used for add; region bookkeeping mismatches will likely leak or fail cleanup.
