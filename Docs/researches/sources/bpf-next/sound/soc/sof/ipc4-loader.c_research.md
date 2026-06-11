# Research: sources/bpf-next/sound/soc/sof/ipc4-loader.c

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-loader.c`
- Purpose: parses IPC4 firmware manifests, tracks base firmware and external libraries, supports split releases, runtime library loading by UUID, and queries booted FW configuration.
- Important symbols: `sof_ipc4_fw_parse_ext_man()` validates ext-manifest/header/module tables and populates `sof_ipc4_fw_library`; `sof_ipc4_complete_split_release()` loads optional `openmodules`/`debug` libraries; `sof_ipc4_find_module_by_uuid()` searches loaded libs then lazily loads a UUID-named external library; `sof_ipc4_query_fw_configuration()` decodes tuple-based FW/HW config replies.
- Dependencies/configuration: depends on firmware file formats from `ext_manifest4.h`, IPC tuple/header definitions, `xarray` storage in `sof_ipc4_fw_data`, platform callback `load_library`, and `sdev->ipc->ops->set_get_data`.
- Integration role: this is the discovery and lifecycle layer for IPC4 modules before topology code can bind widgets to module UUIDs; it also seeds runtime limits like `max_libs_count`, `max_num_pipelines`, and trace mailbox size.
- Risks and study notes: parser is defensive on bounds but still trusts some manifest semantics after size checks; `validate_firmware()` is currently a stub; split-release naming assumes `.ri` basename conventions; module IDs are rewritten with library ID bits via `SOF_IPC4_MOD_LIB_ID_SHIFT`.
