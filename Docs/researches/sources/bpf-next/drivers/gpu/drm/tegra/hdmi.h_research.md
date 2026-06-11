# Research: sources/bpf-next/drivers/gpu/drm/tegra/hdmi.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/hdmi.h`
- Purpose: exhaustive HDMI/SOR/audio register definitions and bitfield macros used by `hdmi.c`.
- Important symbols: SOR state/power/PLL macros, infoframe control fields, audio ACR/N/FS fields, interrupt bits, drive/peak current enumerations, HDA scratch/ELD registers.
- Dependencies/integration: this is the ABI layer between `hdmi.c` and hardware MMIO; TMDS tuning tables in `hdmi.c` are built from these macros.
- Risks/study notes: many values are SoC-generation-specific despite sharing names; `hdmi.c` handles that by selecting different tables/configs. Because offsets are word-indexed in `hdmi.c` (`offset << 2`), these constants are register indices, not byte offsets.
