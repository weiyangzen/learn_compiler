# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.h

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.h`
- Purpose: channel-config data model and related constants for IOSM IPC setup.
- Important symbols: `IPC_MEM_TDS_TRC`, `IPC_MEM_MAX_DL_TRC_BUF_SIZE`, `enum ipc_channel_id`, `struct ipc_chnl_cfg`, `ipc_chnl_cfg_get()`.
- Dependencies/integration: includes `iosm_ipc_mux.h` for pipe and MUX constants; used by channel init and devlink/flash setup.
- Risks: this struct is copied around as configuration state, so field meaning must stay stable across subsystems.
- Study notes: `wwan_port_type` bridges the internal pipe/channel notion to WWAN core-visible port classes such as AT, MBIM, or RPC.
