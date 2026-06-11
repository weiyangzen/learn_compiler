# Research: sources/bpf-next/drivers/bluetooth/hci_bcsp.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_bcsp.c`
- Purpose: Implements the legacy BCSP three-wire UART transport with reliable/unreliable channels, SLIP escaping, CRC option, ACK windowing, and minimal link-establishment handling.
- Important symbols: `struct bcsp_struct` stores tx queues, retransmission timer, sequencing, and receive parser state; `bcsp_prepare_pkt()` builds framed packets; `bcsp_dequeue()` enforces `BCSP_TXWINSIZE`; `bcsp_pkt_cull()` retires acked reliable packets; `bcsp_recv()` is the bytewise state machine; `bcsp_timed_event()` retransmits on timeout.
- Configuration: module params `txcrc` and `hciextn`; packet/channel constants `BCSP_ACK_PKT`, `BCSP_LE_PKT`, BCSP header semantics, and custom CRC nibble-table logic.
- Dependencies: Generic HCI UART core plus sk_buff/timer utilities; no board-resource management.
- Integration role: Registered as protocol `HCI_UART_BCSP`; converts HCI ACL/CMD/SCO traffic into BCSP reliable/unreliable channels and translates received BCSP traffic back into HCI frames or vendor-extension events.
- Risks: Parser is hand-rolled and byte-oriented, so malformed escape sequences, checksum failures, and out-of-order packets are frequent failure paths. Reliability logic relies on small modulo-8 sequence arithmetic and timer-driven retransmission.
- Study notes: Distinguish three packet classes: reliable HCI ACL/CMD, unreliable SCO, and link-establishment packets on channel 1. The `hciextn` path repacks unknown BCSP channels as vendor HCI events.
