# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/Makefile

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/Makefile`
- Purpose: defines the Siena module object graph.
- Important symbols: `sfc-siena-y` core object list; conditional additions for `mtd.o` and `siena_sriov.o`; final target `obj-$(CONFIG_SFC_SIENA) += sfc-siena.o`.
- Dependencies: pulls in shared driver pieces (`selftest.o`, `ethtool_common.o`, `efx_common.o`) plus Siena-specific front-end files.
- Integration role: shows that top-level `selftest.c` is reused by Siena builds, while most runtime plumbing is under `siena/`.
- Risks/study notes: this is the quickest file to confirm whether a source change actually affects the Siena module.
