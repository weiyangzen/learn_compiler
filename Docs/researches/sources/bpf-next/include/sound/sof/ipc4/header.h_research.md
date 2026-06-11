# Research: sources/bpf-next/include/sound/sof/ipc4/header.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/ipc4/header.h`
Purpose: core SOF IPC4 framing, message taxonomy, audio-format payloads, notification payloads, and module-init extension objects. Important content includes `sof_ipc4_msg`, global/module message enums, extensive bitfield macros, `sof_ipc4_audio_format`, module/base-FW config types, notification structs, and debug-slot constants; depends on Linux types and SOF ABI UAPI. Visible risk: `SOF_IPC4_MOD_EXT_EXTENDED_INIT(x)` references `SOF_IPC4_MOD_EXT_EXTENDED_SHIFT`, which is not defined in this snippet, suggesting either a typo or broken macro path; more generally, many macros are getter/setter-like and naming is easy to misuse.
