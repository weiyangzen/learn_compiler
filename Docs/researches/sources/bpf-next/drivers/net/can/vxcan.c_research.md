# Research: sources/bpf-next/drivers/net/can/vxcan.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/vxcan.c`
- **Purpose:** Virtual CAN tunnel pair for cross-namespace communication, analogous to `veth` but for CAN sockets and CAN-family MTUs.
- **Important symbols/config:** `struct vxcan_priv { peer; }`, `vxcan_xmit()`, peer lifecycle helpers (`vxcan_open/close/get_iflink`), MTU/capability handling, and rtnetlink link operations (`vxcan_link_ops`, `vxcan_newlink`, `vxcan_dellink`).
- **Dependencies/integration:** Uses rtnetlink pair creation APIs and CAN SKB extension support. `vxcan_xmit()` clones the SKB, resets `can_gw_hops` in a copied `SKB_EXT_CAN`, and injects into the peer namespace via `netif_rx()`.
- **Risks:** Correctness depends on peer pointer lifetime under RCU and paired unregister ordering; failed SKB extension duplication drops the frame silently except for stats effects. No hardware state exists, so carrier only reflects peer link state.
- **Study notes:** Like `vcan`, capability flags are derived from MTU. Unlike `vcan`, traffic crosses namespaces by delivering to the paired device and updating both source TX and peer RX statistics.
