# Research: sources/bpf-next/include/video/radeon.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/radeon.h`
Massive hardware ABI header for legacy Radeon display/2D/MC/PLL programming: it defines MMIO offsets (`MM_INDEX`, `CRTC_*`, `CP_*`, `SURFACE*`, `RBBM_*`) plus bitfields/macros for clocks, CRT/LVDS/TMDS outputs, AGP, memory controller, blits, and indirect MC/PLL access. Integration is purely by inclusion from low-level Radeon drivers; main risks are generation-specific aliases/duplicates (`MEM_CNTL`/`MC_CNTL`, repeated `AGP_PLL_CNTL`, `SRC_PITCH_OFFSET`), magic values, and easy misuse of reset/power bits, so study it grouped by engine block rather than as a flat list.
