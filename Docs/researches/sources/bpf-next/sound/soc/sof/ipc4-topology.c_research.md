# Research: sources/bpf-next/sound/soc/sof/ipc4-topology.c

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-topology.c`
- Purpose: parses IPC4 topology tokens, maps widgets to FW modules, prepares IPC payloads for module/pipeline creation, configures routes, controls, DAI blobs, resource/CPC accounting, and manifest/NHLT data.
- Important symbols: token tables (`ipc4_token_list`, per-widget token lists); widget setup/prep/free functions for copiers, pipelines, gain, mixer, SRC/ASRC, process modules; `sof_ipc4_widget_setup()` creates module/pipeline instances; `sof_ipc4_route_setup()` binds queues; `sof_ipc4_control_setup()` allocates per-control IPC state.
- Dependencies/configuration: depends on SOF topology token framework, NHLT helpers, firmware module lookup via UUID, CPC lookup from manifest, multiple IDAs (`pipeline_ida`, `alh_group_ida`, per-module `m_ida`), and many IPC4 layout helpers from `ipc4-topology.h`.
- Integration role: this is the IPC4 topology engine behind `ipc4_tplg_ops`; it turns static topology data plus runtime hw_params into concrete FW init/bind messages and prepares the objects later used by PCM/control code.
- Risks and study notes: this file carries most of the policy complexity; format-selection paths assume topology conventions such as paired pin-0 input/output formats; ChainDMA is a major alternative flow with many early exits; queue-id assignment can come from explicit pin bindings or dynamic IDA allocation; `ignore_cpc` module param forces max-frequency behavior by zeroing CPC.
