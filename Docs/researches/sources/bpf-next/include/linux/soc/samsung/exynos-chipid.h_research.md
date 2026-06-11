# Research: sources/bpf-next/include/linux/soc/samsung/exynos-chipid.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/samsung/exynos-chipid.h`
- Purpose: register offsets and bitfield definitions for Exynos CHIPID interpretation.
- Important symbols: product/package/lot/aux-info register offsets and many field masks/shifts, especially for Exynos5422 binning/SG data.
- Dependencies/integration: used by chip-ID and speed-binning code to extract package and auxiliary calibration data.
- Risks/study notes: all fields are raw masks/shifts; misuse across SoC generations is easy because the header mixes generic and Exynos5422-specific definitions.
