# Research: sources/bpf-next/sound/soc/intel/avs/boards/Kconfig

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/boards/Kconfig`
Purpose: build-time feature matrix for AVS machine drivers. Important configuration is `SND_SOC_INTEL_AVS_CARDNAME_OBSOLETE` plus one tristate per board driver; many entries `select` codec drivers and depend on `I2C`, `MFD_INTEL_LPSS`, `DEBUG_FS`, or x86. Integration role: determines which platform drivers in `boards/` are compiled and whether obsolete card naming is defaulted on. Risks/study notes: runtime board selection can still find a board whose machine driver was not built, so Kconfig coverage must track `board_selection.c` tables.
