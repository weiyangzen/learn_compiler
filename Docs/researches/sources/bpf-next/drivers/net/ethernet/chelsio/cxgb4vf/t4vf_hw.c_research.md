# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_hw.c

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_hw.c`
Implements VF-side hardware/firmware control plane: mailbox transport, adapter discovery, queue/BAR2 geometry queries, RSS/VI/MAC programming, stats reads, and firmware event handling.

- `t4vf_wr_mbox_core()` is the core primitive: serializes access with `mbox_lock` plus a wait list, writes mailbox payloads, transfers ownership to firmware, polls for completion, logs commands, and returns firmware error codes as negative errno-style values.
- Adapter bring-up uses `t4vf_wait_dev_ready()` and `t4vf_prep_adapter()` to identify chip generation, default parameters, doorbell format, and MPS TCAM size.
- Parameter discovery functions (`t4vf_get_sge_params()`, `t4vf_get_vpd_params()`, `t4vf_get_dev_params()`, `t4vf_get_rss_glb_config()`, `t4vf_get_vfres()`) translate firmware/register values into `adapter->params`.
- Link/port management is split between initial setup `t4vf_port_init()`, live refresh `t4vf_update_port_info()`, and asynchronous firmware reply processing `t4vf_handle_fw_rpl()`/`t4vf_handle_get_port_info()`.
- Configuration/control entry points include VI alloc/free/enable, Rx mode changes, RSS table programming, MAC exact/hash filter management, and queue frees (`t4vf_iq_free()`, `t4vf_eth_eq_free()`).
- BAR2 queue-register math lives in `t4vf_bar2_sge_qregs()`, which determines whether “inferred queue ID” doorbells are usable.
- Risks: mailbox size/ownership rules vary by chip; old firmware fallback paths are explicitly handled for port caps and `SGE_CONTROL2`; several functions assume firmware ABI stability and correct endian conversion.
- Study notes: this file is the control-plane companion to `sge.c`; read mailbox code first, then parameter fetch, then link/event handling.
