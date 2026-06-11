# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_coredump.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_coredump.c`
- Purpose: coredump retrieval helpers for IOSM devlink, including file-list acquisition and per-region data collection.
- Important symbols: `ipc_coredump_collect()`, `ipc_coredump_get_list()`, `MAX_CD_LIST_SIZE`, `MAX_DATA_SIZE`.
- Dependencies/integration: depends on `ipc_devlink_send_cmd()` and `ipc_imem_sys_devlink_read()` to talk to the modem; feeds devlink region snapshots and status updates.
- Risks: `ipc_coredump_collect()` loops until `remaining == 0`, so a successful zero-byte read would stall indefinitely; correctness also depends on `actual_size` having been prevalidated against region size.
- Study notes: `rpsi_cmd_coredump_start` parses and records modem-reported file sizes, while `rpsi_cmd_coredump_end` is used to terminate collection after the last region.
