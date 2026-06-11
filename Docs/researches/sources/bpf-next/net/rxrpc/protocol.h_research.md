# Research: sources/bpf-next/net/rxrpc/protocol.h

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/protocol.h`
- Purpose: defines the on-wire ABI: `struct rxrpc_wire_header`, `rxrpc_jumbo_header`, ACK payload/trailer, RxKAD challenge/response, and RxGK header/response, along with packet-type, flag, ACK-reason, CID-layout, and jumbo-size constants.
- Integration/risk/study: this header is the compatibility contract for all send/receive/security code in the subset. The packed layouts, shared flag bit `0x20` (`RXRPC_JUMBO_PACKET` vs `RXRPC_SLOW_START_OK`), and `RXRPC_JUMBO()` size math are especially important when reasoning about PMTU, checksum coverage, and subpacket parsing.
