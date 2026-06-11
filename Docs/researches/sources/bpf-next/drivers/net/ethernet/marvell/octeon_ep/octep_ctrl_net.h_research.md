# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_net.h

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_net.h`
- Purpose: defines the network-control protocol messages exchanged over the control mailbox.
- Important symbols: command enums (`OCTEP_CTRL_NET_H2F_CMD_*`, `F2H_CMD_*`), request/response headers, payload structs for MTU/MAC/state/link-info/offloads, and `struct octep_ctrl_net_wait_data`.
- Dependencies/integration: imports `octep_cp_version.h` and references stats/fw-info types that come from the main driver headers; its packed structs are the protocol ABI used by `octep_ctrl_net.c`.
- Risks: protocol structs are `__packed`, so field alignment is fixed but performance and unaligned access assumptions matter; comments contain a few typos but the layout itself is straightforward.
- Study notes: `union octep_ctrl_net_max_data` defines the maximum mailbox payload buffer size used for receive polling.
