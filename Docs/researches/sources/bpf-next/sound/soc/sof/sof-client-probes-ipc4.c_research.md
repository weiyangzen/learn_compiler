# Research: sources/bpf-next/sound/soc/sof/sof-client-probes-ipc4.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client-probes-ipc4.c`
- Purpose: IPC4 implementation of the SOF client probe API.
- Important symbols/configuration: hard-coded probe-module UUID lookup in `sof_ipc4_probe_get_module_info()`; `ipc4_probes_init()/deinit()` send module instance create/delete IPCs; point enumeration and connect/disconnect are expressed as IPC4 large-config set/get operations using `SOF_IPC4_PROBE_*` parameter IDs; `ipc4_probe_ops` exports the ops table.
- Dependencies/integration: depends on IPC4 header macros, `ipc4-priv.h`, `sof_client_ipc4_find_module()`, `sof_client_ipc_set_get_data()`, and widget lookup helpers for human-readable probe-point printing.
- Risks: hard-coded UUID and DMA-type encoding are firmware ABI assumptions; returned point counts are trusted enough to drive host allocations/copies; uses `INVALID_PIPELINE_ID` sentinel instead of a real pipeline.
- Study notes: this file shows the more dynamic, module/param-ID-centric IPC4 control model contrasted with the fixed-message IPC3 probe implementation.
