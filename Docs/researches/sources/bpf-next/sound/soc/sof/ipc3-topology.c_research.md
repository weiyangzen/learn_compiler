# Research: sources/bpf-next/sound/soc/sof/ipc3-topology.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/ipc3-topology.c`
- Purpose: IPC3 topology parser/builder for widgets, controls, pipelines, routes, DAI configs, manifest ABI checks, suspend/resume pipeline rebuild/teardown, and event binding.
- Important symbols: token tables (`*_tokens`, `ipc3_token_list`), widget alloc/setup helpers (`sof_comp_alloc()`, `sof_ipc3_widget_setup_comp_*`), process mapping, DAI link loaders (`sof_link_*_load`), control loaders (`sof_ipc3_control_load_*`), keyword-detect DAPM event flow, pipeline setup/teardown helpers, DAI config runtime updater `sof_ipc3_dai_config()`, manifest parser `sof_ipc3_parse_manifest()`, and exported `ipc3_tplg_ops`.
- Dependencies: ALSA topology objects, SOF token parsing helpers, IPC message structs, runtime widget/route/PCM/DAI lists, firmware ABI version info, and control ops from `ipc3-control.c`.
- Integration role: this is the main IPC3 topology engine: it transforms topology binary metadata into IPC objects, sends them to DSP, and manages their lifecycle across suspend/resume and dynamic pipeline cases.
- Risks: very stateful. Widget `private` payload shape depends on widget type; use counts and `dynamic_pipeline_widget` flags affect suspend/resume behavior; DAI config behavior changes with firmware ABI. Control/private blob validation is strict and failure-prone if topology data is inconsistent.
- Study notes: the file breaks into three themes: token decoding, object construction, and lifecycle management. `tplg_ipc3_widget_ops` and `ipc3_tplg_ops` are the quickest map of its surface area.
