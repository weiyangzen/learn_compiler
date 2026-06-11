# Research: sources/bpf-next/net/rxrpc/local_event.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/local_event.c`
- Purpose: handles local endpoint VERSION traffic. `rxrpc_gen_version_string()` formats a fixed 65-byte `"linux-<UTS_RELEASE> AF_RXRPC"` banner; `rxrpc_send_version_request()` builds a `rxrpc_wire_header` reply from `rxrpc_skb(skb)->hdr`, extracts the peer address with `rxrpc_extract_addr_from_skb()`, and sends via `kernel_sendmsg(local->socket, ...)`.
- Integration/risk/study: depends on `struct rxrpc_local`, skb private metadata, and tracepoints. The reply mirrors epoch/cid/callNumber/serviceId from the received packet and flips `RXRPC_CLIENT_INITIATED` from the requester. Notable detail: it sends `sizeof(rxrpc_version_string)`, so the wire payload includes the full fixed buffer, not `strlen()`.
