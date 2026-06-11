# Research: sources/bpf-next/sound/soc/sof/sof-audio.h

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-audio.h`
- Purpose: main SOF audio/topology data model and IPC callback interface definitions.
- Important symbols/configuration: defines `struct sof_ipc_pcm_ops`, `struct sof_ipc_tplg_ops`, widget/control/PCM/pipeline/route structs, token enums, DAI helper constants, and common helpers/macros like `WIDGET_IS_DAI()` and `SOF_WIDGET_MAX_NUM_PINS`.
- Dependencies/integration: shared across PCM, topology, IPC3/IPC4-specific code, and client/probe helpers.
- Risks: many invariants are implicit in comments, especially widget pin limits, flex-array layout, pipeline use-counting, and lock expectations around `use_count`.
- Study notes: read this before following `pcm.c` or `sof-audio.c`; it provides the vocabulary for nearly all higher-level SOF audio code.
