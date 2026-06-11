# Research: sources/bpf-next/sound/soc/sof/sof-client-probes-ipc3.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client-probes-ipc3.c`
- Purpose: IPC3 implementation of the SOF client probe API.
- Important symbols/configuration: packed IPC3 structs for probe init/info/add/remove; `ipc3_probes_init()` sends `SOF_IPC_PROBE_INIT` with extractor stream tag and buffer size; `ipc3_probes_points_info()` only supports `PROBES_INFO_ACTIVE_PROBES`; `ipc3_probe_ops` exports the ops table.
- Dependencies/integration: called through the SOF client probe layer; relies on `sof_client_ipc_tx_message*()` helpers and IPC3 command encodings from `sound/sof/header.h`.
- Risks: no semantic validation of descriptors beyond allocation and copy; INIT/DEINIT and point add/remove lifetime rules are documented in comments but enforced by caller/firmware.
- Study notes: this is a clear example of the older fixed-struct IPC3 style.
