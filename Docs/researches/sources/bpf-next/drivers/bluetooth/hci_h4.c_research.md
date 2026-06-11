# Research: sources/bpf-next/drivers/bluetooth/hci_h4.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_h4.c`
- Purpose: Minimal H4 UART transport plus the shared `h4_recv_buf()` frame reassembly helper used by multiple Bluetooth UART drivers.
- Important symbols: `struct h4_struct` with `rx_skb` and `txq`; `h4_enqueue()` prepends the packet type byte; `h4_recv()` delegates to `h4_recv_buf()`; `h4_recv_pkts[]` defines ACL/SCO/EVENT/ISO frame formats.
- Dependencies: HCI UART core and Bluetooth receive callbacks such as `hci_recv_frame()`.
- Integration role: Baseline HCI UART protocol `HCI_UART_H4`. More importantly, `h4_recv_buf()` is exported and reused by Broadcom, Intel, TI HCILL, Marvell, and any transport that still consumes H4-style framing with custom extra packet types.
- Risks: `h4_recv_buf()` is generic but subtle: it tracks expected header/data lengths, tailroom checks, and post-frame alignment padding. Bad packet tables or wrong `alignment`/`padding` settings can misframe subsequent packets.
- Study notes: The reusable parser is the main artifact here. Understand `struct h4_recv_pkt` fields (`type`, `hlen`, `loff`, `lsize`, `maxlen`) since many other drivers extend H4 by adding custom packet types to this machinery.
