# Research: sources/bpf-next/sound/soc/sof/ipc4-telemetry.c

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-telemetry.c`
- Purpose: exposes IPC4 exception/coredump telemetry slot contents through debugfs as a raw readable buffer.
- Important symbols: `sof_ipc4_query_exception_address()` locates the telemetry debug slot and returns an MMIO address past the separator word; `sof_telemetry_entry_read()` copies out up to `SOF_IPC4_DEBUG_SLOT_SIZE - 4`; `sof_ipc4_create_exception_debugfs_node()` registers the `exception` file.
- Dependencies/configuration: depends on debug slot discovery helper `sof_ipc4_find_debug_slot_offset_by_type()`, MMIO `bar[]` mapping, debugfs, and `snd_sof_dfsentry` bookkeeping.
- Integration role: diagnostic sidecar for postmortem FW exception capture, separate from streaming mtrace logs.
- Risks and study notes: no parsing/validation of coredump payload happens here, only raw export; returns `-EFAULT` if the slot is absent; the “skip first separator magic” convention must stay aligned with `ipc4-telemetry.h`.
