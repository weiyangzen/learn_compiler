# Research: sources/bpf-next/include/sound/sof/dai.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/dai.h`
Purpose: generic SOF DAI-format and DAI-config ABI. Important symbols: `SOF_DAI_FMT_*` bus-format/clocking macros, config-stage flags, `enum sof_ipc_dai_type`, packed `sof_ipc_dai_config` with platform-specific union members, and `sof_dai_private_data`; depends on all per-vendor DAI headers. Study notes: this is the dispatch layer tying a DAI type to one union member, so enum/union mismatches or ABI-version confusion are high-risk.
