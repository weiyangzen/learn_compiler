# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.c`
- Purpose: static modem channel/pipe configuration table plus a getter that materializes per-channel settings.
- Important symbols: `modem_cfg[]`, `IPC_MEM_MAX_*` buffer/TD limits, `IRQ_ACC_BACKOFF_MUX`, `ipc_chnl_cfg_get()`.
- Dependencies/integration: uses `linux/wwan.h` port types and constants from `iosm_ipc_mux.h`; other IOSM subsystems call `ipc_chnl_cfg_get()` to initialize channels.
- Risks: getter checks only `index >= ARRAY_SIZE` and does not reject negative values; the comment “reserve element zero for flash channel” does not match the visible table order, so either the comment is stale or consumers use a different indexing convention.
- Study notes: only the MUX IP interface gets a nonzero accumulation backoff (`1000 usec`); flash/coredump shares pipes `0/1` but is the last table entry.
