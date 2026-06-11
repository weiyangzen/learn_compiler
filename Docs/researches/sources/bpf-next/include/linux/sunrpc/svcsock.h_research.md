# Research: sources/bpf-next/include/linux/sunrpc/svcsock.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/svcsock.h`
Purpose: socket-backed implementation details for SUNRPC server transports. Important symbols/config: `struct svc_sock`, fragment assembly state (`sk_marker`, `sk_tcplen`, `sk_datalen`), saved socket callbacks, receive page cache, handshake completion, and APIs like `svc_recv()`, `svc_send()`, `svc_addsock()`. Dependencies/integration: extends `svc_xprt` and uses RPC record-fragment constants from `msg_prot.h`. Risks/study notes: TCP fragment/header assembly is protocol-critical; callback replacement/restoration around sockets is teardown-sensitive; temporary/anonymous socket flags affect rpcbind exposure and aging.
