# Research: sources/bpf-next/drivers/bluetooth/btrsi.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btrsi.c`
- Purpose: Bluetooth HCI glue for Redpine/RSI combo chips, attaching Bluetooth to the vendor coexistence/protocol layer.
- Important symbols/configuration: `rsi_hci_adapter` bridges `rsi_proto_ops` and `struct hci_dev`; DMA alignment/headroom constants define how much space the underlying coexistence layer needs.
- Data path: TX in `rsi_hci_send_pkt()` counts HCI stats, ensures enough headroom and 8-byte alignment, then passes the skb to `proto_ops->coex_send_pkt(..., RSI_BT_Q)`; RX in `rsi_hci_recv_pkt()` extracts packet length from the RSI frame descriptor, copies payload after `RSI_FRAME_DESC_SIZE`, sets HCI packet type from byte 14, and forwards it to `hci_recv_frame()`.
- Integration role: exported `rsi_bt_ops` gives the broader RSI stack attach/detach/recv hooks; `rsi_hci_attach()` allocates/registers the HCI device and chooses `HCI_SDIO` vs `HCI_USB` based on the host interface reported by RSI core.
- Dependencies: RSI core headers and callbacks from `net/rsi_91x.h`, HCI core, skb helpers, and alignment utilities.
- Risks: RX trusts descriptor layout and length extracted from the incoming frame; TX may reallocate and realign skb memory, so callers must not assume the original skb survives; open/close/flush are no-ops, so transport lifecycle is managed almost entirely by the parent RSI stack.
- Study notes: this file is intentionally thin. The real transport, power, and coexistence policy live in the RSI core; this layer only adapts that stack to the Bluetooth HCI API.
