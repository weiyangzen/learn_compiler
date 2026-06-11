# Research: sources/bpf-next/sound/soc/sof/ipc4-topology.h

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-topology.h`
- Purpose: IPC4 topology/private ABI definitions for module configs, pipeline metadata, copier/gateway payloads, control payloads, and process-module extended pin formats.
- Important symbols: scheduling/resource macros (`SOF_IPC4_FW_PAGE`, `SOF_IPC4_FW_ROUNDUP`, object sizes); node/DAI/ChainDMA constants; structs such as `sof_ipc4_pipeline`, `sof_ipc4_pin_format`, `sof_ipc4_available_audio_format`, `sof_ipc4_copier[_data]`, `sof_ipc4_control_data`, `sof_ipc4_gain`, `sof_ipc4_process`, and control param IDs 200/201/202.
- Dependencies/configuration: depends on public IPC4 headers for base structs/macros; many of these types are serialized directly into FW IPC payloads, so packing and field order are ABI-relevant.
- Integration role: the schema backing topology parsing and module/control setup in `ipc4-topology.c`, `ipc4-control.c`, and PCM/route configuration paths.
- Risks and study notes: comments encode important semantic rules, especially around ChainDMA, ALH multi-gateway addressing, and process-module pin-format extension layout; changes here have broad cross-file impact because most `.c` files reinterpret these payload structs directly.
