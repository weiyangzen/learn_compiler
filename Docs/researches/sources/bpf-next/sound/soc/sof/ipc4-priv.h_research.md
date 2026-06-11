# Research: sources/bpf-next/sound/soc/sof/ipc4-priv.h

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-priv.h`
- Purpose: private IPC4 driver declarations shared across implementation files: core state structs, enums, exported ops tables, and helper prototypes.
- Important symbols: `struct sof_ipc4_fw_module`, `sof_ipc4_fw_library`, `sof_ipc4_fw_data`; `enum sof_ipc4_mtrace_type`; extern ops objects `ipc4_loader_ops`, `ipc4_tplg_ops`, `tplg_ipc4_control_ops`, `ipc4_pcm_ops`, `ipc4_mtrace_ops`.
- Dependencies/configuration: pulls in manifest and IPC header types plus `sof-priv.h`; stores platform hooks such as `load_library()` and `intel_configure_mic_privacy()`.
- Integration role: central contract binding loader, topology, PCM, tracing, and control code together around the shared `sdev->private` IPC4 payload.
- Risks and study notes: `fw_lib_xa`, `max_libs_count`, and `pipeline_state_mutex` are the key shared resources to track across files; comments define important invariants like library ID 0 being reserved for base firmware.
