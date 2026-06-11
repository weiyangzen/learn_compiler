# Research: sources/bpf-next/drivers/memory/samsung/exynos-srom.h

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/samsung/exynos-srom.h`
Purpose: register offsets and bitfield shifts for Exynos SROMC.

Important symbols/configuration:
- Offsets for `BW` and `BC0..BC5`.
- Packed per-chip-select field layout in `EXYNOS_SROM_BW`.
- Timing field shifts for `BCx`: `PMC`, `TACP`, `TCAH`, `TCOH`, `TACC`, `TCOS`, `TACS`.

Dependencies/integration:
- Consumed by `exynos-srom.c`; there is no logic here.

Risks:
- The comment says BW holds 4 x 4-bit settings for NCS0-NCS3, but defines shifts up to NCS5; readers need to trust SoC-specific context rather than the comment alone.
- No masks for `BCx` fields; caller must supply properly ranged values.

Study notes:
- This header is minimal but enough to decode `exynos_srom_configure_bank()` writes.
