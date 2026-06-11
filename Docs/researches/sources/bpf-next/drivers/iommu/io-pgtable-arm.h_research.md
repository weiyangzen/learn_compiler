# Research: sources/bpf-next/drivers/iommu/io-pgtable-arm.h

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/io-pgtable-arm.h`
Purpose: Small constant header for ARM LPAE TCR/VTCR-related encodings used by the generic ARM io-pgtable code.

Important symbols/configuration: Granule encodings `ARM_LPAE_TCR_TG*`, shareability `ARM_LPAE_TCR_SH_*`, cacheability `ARM_LPAE_TCR_RGN_*`, and physical size encodings `ARM_LPAE_TCR_PS_*`.

Dependencies/integration/risks/study notes: Pure macro layer consumed by `io-pgtable-arm.c`; low direct risk but any mismatch would corrupt table-control register programming. Best treated as a decoder/reference sheet.
