# Research: sources/bpf-next/include/sound/sof/info.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/info.h`
Purpose: SOF firmware-ready/version/extended-info ABI. Important symbols are firmware info flags, extended-data type/region enums, `sof_ipc_fw_version`, `sof_ipc_fw_ready`, window descriptors, compiler-version, probe-support, and debug-ABI structs; depends on `header.h` and `stream.h`. Study note: host bring-up logic likely consumes this immediately after boot, making ABI correctness here critical for firmware compatibility checks.
