# Research: sources/bpf-next/include/sound/sof/ext_manifest4.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/ext_manifest4.h`
Purpose: alternative/extensible manifest format for IPC4-era firmware images. Important structs are `sof_ext_manifest4_hdr`, `sof_man4_fw_binary_header`, `sof_man4_module`, `sof_man4_module_config`, and segment descriptors; depends on UUID definitions. Study note: this file documents the on-disk firmware image layout, so it is central for firmware packers/loaders and highly sensitive to field-size changes.
