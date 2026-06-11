# Research: sources/bpf-next/sound/soc/sof/ipc4-telemetry.h

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-telemetry.h`
- Purpose: defines the IPC4 telemetry/coredump binary format exposed in the exception debug slot.
- Important symbols: target enum `sof_ipc4_coredump_tgt_code`; header IDs `COREDUMP_HDR_ID0/1`, `COREDUMP_ARCH_HDR_ID`; packed structs `sof_ipc4_coredump_hdr`, `sof_ipc4_coredump_arch_hdr`, `sof_ipc4_telemetry_slot_data`.
- Dependencies/configuration: binary ABI header only; packed layout matters for consumers reading raw slot bytes.
- Integration role: shared format description for exception dump producers/consumers; paired directly with `ipc4-telemetry.c`.
- Risks and study notes: this header does not define parser logic, only layout; separator and header-version constants are the first things to verify when decoding captures.
