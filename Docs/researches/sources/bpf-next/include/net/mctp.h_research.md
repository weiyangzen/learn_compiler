# Research: sources/bpf-next/include/net/mctp.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mctp.h`
Purpose: internal MCTP transport, socket, routing, neighbor, and flow definitions. Important symbols include `mctp_hdr` and bit macros, address helper inlines, `mctp_sock`, `mctp_sk_key` with detailed locking/lifetime comments, skb control block helpers, route/dst structs, neighbor structs, and route/device API prototypes. Dependencies span skbuff, sockets, net namespaces, and MCTP UAPI/device headers; integration role is the core contract between MCTP sockets, routing, device bindings, and reassembly/tag tracking. Risks/study notes: this file carries substantial concurrency rules around `mctp_sk_key` refs vs `keys_lock`; `mctp_cb()` relies on a magic marker for debugging; route objects are RCU-managed and must not outlive grace periods.
