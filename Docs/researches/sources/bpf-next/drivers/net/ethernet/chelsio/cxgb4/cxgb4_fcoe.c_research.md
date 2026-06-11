# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_fcoe.c

Source group: `group-002433-56f563b3ce8a`
Grouped report: `Docs/researches/groups/group-002433-56f563b3ce8a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_fcoe.c`
- Purpose: optional FCoE offload enable/disable logic plus a frame-format validator for supported SOF/EOF markers.
- Important symbols:
  - `cxgb_fcoe_sof_eof_supported()`: checks FCoE SOF from the network header and EOF from the last byte before trailer end.
  - `cxgb_fcoe_enable()` / `cxgb_fcoe_disable()`: toggle `NETIF_F_FCOE_CRC`, `vlan_features`, `fcoe_mtu`, and the per-port `CXGB_FCOE_ENABLED` flag.
- Dependencies/configuration:
  - Entire file is built only under `CONFIG_CHELSIO_T4_FCOE`.
  - Depends on `fc_fs.h`, `libfcoe.h`, `skb_network_header()`, and core driver types.
- Integration role:
  - Small feature gate layered on top of the regular netdevice, not a standalone protocol engine.
  - Uses standard netdevice feature bits so higher layers can discover hardware FCoE CRC support.
- Risks:
  - Only supports `FC_SOF_I3`/`FC_SOF_N3` and `FC_EOF_N`/`FC_EOF_T`; other legal variants would be rejected here.
  - Enable path requires non-T4 chips and full driver init; callers need to handle `-EINVAL`.
- Study notes:
  - This is intentionally minimal; the interesting behavior is mostly feature-bit toggling and protocol marker validation.
