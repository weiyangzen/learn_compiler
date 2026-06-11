# Research: sources/bpf-next/sound/soc/intel/catpt/pcm.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/pcm.c`
ALSA SoC frontend/backend implementation for CATPT streams: static topology templates, stream lifetime (`startup`/`hw_params`/`prepare`/`trigger`), page-table packing, volume/mute controls, DAPM widgets/routes, and component registration. Integration points are IPC allocation/controls, `pm_runtime` for SSP format programming, and loader-populated module metadata; study `catpt_arrange_page_table()`, `catpt_dai_hw_params()`, `catpt_stream_update_position()`, and `catpt_arm_stream_templates()`, while watching risks like runtime mutation of global template objects, hardcoded half-buffer offload behavior, and stubbed WAVES controls that currently do nothing.
