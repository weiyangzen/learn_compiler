# Research: sources/bpf-next/sound/soc/intel/avs/boards/probe.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/boards/probe.c`
Purpose: special debug/probing machine driver exposing a compress probe capture path. Important symbols are the single dummy-codec DAI link with CPU DAI `"Probe Extraction CPU DAI"` and card name `"AVS PROBE"`. Dependencies are just ASoC core and the AVS debug/probe component created elsewhere. Integration role: debug-only companion to `avs_register_probe_board()` under `CONFIG_DEBUG_FS`. Risks/study notes: intentionally minimal; usefulness depends entirely on separate probe-point debugfs IPC machinery.
