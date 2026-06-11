# Research: sources/bpf-next/drivers/nvmem/layouts/Kconfig

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/layouts/Kconfig`
Purpose: Kconfig submenu for pluggable NVMEM layout parsers.

Important configuration: `NVMEM_LAYOUTS` depends on `OF`; concrete parsers are `NVMEM_LAYOUT_SL28_VPD`, `NVMEM_LAYOUT_ONIE_TLV`, and `NVMEM_LAYOUT_U_BOOT_ENV`.

Dependencies/integration: selected by top-level `drivers/nvmem/Kconfig` and compiled by `layouts/Makefile`.

Risks/study notes: this governs parser availability only; providers can still expose fixed-layout cells without these modules because fixed-layout is handled in `core.c`.
