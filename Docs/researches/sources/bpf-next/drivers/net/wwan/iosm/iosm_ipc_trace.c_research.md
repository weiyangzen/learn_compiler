# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_trace.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_trace.c`
- Purpose: exposes modem trace data through `debugfs` and relayfs, and opens/closes a dedicated trace control channel on demand.
- Important symbols/configuration: relay sizing is fixed by `IOSM_TRC_SUB_BUFF_SIZE` and `IOSM_TRC_N_SUB_BUFF`; `ipc_trace_port_rx()` writes received trace payloads to the relay channel; `ipc_trace_ctrl_file_write()` toggles `TRACE_ENABLE`/`TRACE_DISABLE` by opening or closing the control port.
- Dependencies/integration: depends on `debugfs`, `relay`, IMEM channel helpers (`ipc_imem_sys_port_open/close`, `ipc_imem_channel_init`, `ipc_chnl_cfg_get`), and the parent device’s `debugfs_dir`.
- Risks/study notes: enable/disable is mutex-protected, but relay/debugfs creation return values are not validated here; trace receive path always frees the skb after relay write.
