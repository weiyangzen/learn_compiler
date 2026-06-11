# Research: sources/bpf-next/sound/soc/intel/boards/sof_cirrus_common.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_cirrus_common.c`
- Purpose: Shared helpers for Cirrus CS35L41/CS35L53 speaker-amp integrations on SOF boards.
- Important symbols/config: `cs35l41_init()` adds 4-position speaker widgets/routes/controls; `cs35l41_hw_params()` derives BCLK via `sof_dai_get_bclk()`, programs both DAI and component sysclk, and sets per-amp channel maps; `cs35l41_compute_codec_conf()` discovers ACPI instances `CSC3541` UIDs 0-3 and maps them to fixed prefixes `WL/WR/TL/TR`.
- Dependencies/integration: Exports `cs35l41_set_dai_link()` and `cs35l41_set_codec_conf()`; depends on ACPI enumeration and Cirrus codec constants from `cs35l41.h`.
- Risks/study notes: Global arrays `cs35l41_components` and `cs35l41_codec_conf` are populated at runtime. Discovery expects 2 or 4 amps; other counts only warn. UID-to-position mapping is hardcoded and is part of platform convention.
