# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.h

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.h`
- Purpose: exported VND API for RMNET link management and datapath accounting.
- Important symbols: creation/deletion (`rmnet_vnd_newlink`, `rmnet_vnd_dellink`), queue control (`rmnet_vnd_do_flow_control`), RX/TX fixups/stats, setup, and real-device MTU validation/update helpers.
- Dependencies/integration: consumed by handler code and likely rtnl/newlink plumbing elsewhere.
- Risks/study notes: callers need to honor the split between logical VND state and underlying real device state; `rx_fixup`/`tx_fixup` are stats hooks, not skb rewriters beyond accounting.
