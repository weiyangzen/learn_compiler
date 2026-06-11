# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_vf_rep.c

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_vf_rep.c`
- Purpose: VF representor netdev implementation for switchdev mode. It exposes synthetic netdevices for VFs and tunnels packets/control/state changes to firmware through the parent PF/VF device.
- Important symbols: `lio_vf_rep_send_soft_command`, `lio_vf_rep_open/stop`, `lio_vf_rep_pkt_xmit`, `lio_vf_rep_pkt_recv`, `lio_vf_rep_fetch_stats`, `lio_vf_rep_create/destroy`, `lio_vf_rep_netdev_event`, `lio_vf_rep_ndev_ops`.
- Configuration/protocol: uses `LIO_VF_REP_REQ_*` request types, `OPCODE_NIC_VF_REP_CMD`, `OPCODE_NIC_VF_REP_PKT`, switchdev gating via `oct->eswitch_mode == DEVLINK_ESWITCH_MODE_SWITCHDEV`, and periodic stats polling.
- Dependencies: depends on `lio_vf_rep.h` request/response ABI, parent `struct octeon_device`, shared soft-command machinery, and `octeon_register_dispatch_fn()` to receive representor packets.
- Integration role: bridges Linux representor semantics to LiquidIO firmware. Open/stop/MTU/name changes become control messages; egress packets are sent on the parent IQ with `OPCODE_NIC_VF_REP_PKT`; ingress packets are dispatched back to the matching representor by `ifidx`.
- Risks: visible limitations are strict single-buffer packet handling on both RX and TX (`buffer_count > 1` and `nr_frags != 0` are dropped), synthetic port naming depends on `pf_num` and a fixed 64-VF slotting scheme, and stats are firmware-polled rather than directly synchronized with traffic completion.
- Study notes: the representor data path is intentionally small; the key pieces are the request ABI, `ifidx` mapping in `lio_vf_rep_get_ndev()`, and the notifier that syncs netdev rename/register events back to firmware.
