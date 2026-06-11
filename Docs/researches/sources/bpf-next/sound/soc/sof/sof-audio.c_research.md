# Research: sources/bpf-next/sound/soc/sof/sof-audio.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-audio.c`
- Purpose: topology runtime engine for widgets, routes, pipelines, and lookup helpers.
- Important symbols/configuration: `is_aggregated_dai()` skips synthetic DAI instances with nonzero numeric suffixes; `sof_widget_setup()`/`sof_widget_free()` manage use counts, core refs, DAI config, and pipeline-complete state; `sof_route_setup()` and `sof_setup_pipeline_connections()` program inter-widget links; `sof_widget_list_prepare/setup/free/unprepare()` are the main PCM-facing lifecycle helpers.
- Dependencies/integration: consumed directly by `pcm.c`; depends on IPC-specific topology ops, DAPM graph traversal, and DSP core get/put wrappers from `ops.h`.
- Risks: recursive traversal and error unwinding are intricate; routing behavior depends on pipeline direction metadata; aggregated-DAI detection is naming-convention-based rather than schema-driven.
- Study notes: this file explains how SOF turns ASoC topology/DAPM objects into firmware widget instances and route IPCs.
