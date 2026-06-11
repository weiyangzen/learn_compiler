# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_devlink.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_devlink.c`
- Purpose: IOSM devlink implementation for flash updates, runtime params, coredump region management, and modem command submission.
- Important symbols: global `list[]` of coredump regions, `iosm_devlink_params[]`, `ipc_devlink_flash_update()`, `ipc_devlink_send_cmd()`, `ipc_devlink_coredump_snapshot()`, `ipc_devlink_create_region()`, `ipc_devlink_init()/deinit()`.
- Dependencies/integration: depends on coredump helpers, flash helpers, channel config, IPC IMEM I/O, and devlink core; it also opens a dedicated flash/coredump control channel via `ipc_imem_channel_init()`.
- Risks: `list[]` is static global state and is mutated (`entry`, `actual_size` via `cd_file_info`), so multiple device instances would share it; flash-update dispatch trusts a custom image header/magic and only recognizes `PSI`/`EBL`/`FLS`.
- Study notes: init sequence is `devlink_alloc -> params register -> coredump regions create -> flash channel setup -> devlink register`; snapshot collection sends `coredump_end` only after the last region, which encodes ordering assumptions into the workflow.
