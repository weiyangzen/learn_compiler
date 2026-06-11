# Research: sources/bpf-next/net/qrtr/qrtr.h

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/qrtr.h`
- Purpose: minimal public internal header for QRTR endpoint registration/posting and nameservice lifecycle.
- Important symbols: `struct qrtr_endpoint` with `xmit` callback and private `node`, `QRTR_EP_NID_AUTO`, and prototypes for `qrtr_endpoint_register()`, `qrtr_endpoint_unregister()`, `qrtr_endpoint_post()`, `qrtr_ns_init()`, and `qrtr_ns_remove()`.
- Dependencies: consumers need only `struct sk_buff` plus Linux types.
- Integration role: defines the transport-driver contract used by `smd.c`, `mhi.c`, and `tun.c`.
- Risks and study notes: ownership contract on `xmit` is explicit and important: transport drivers must free or consume the SKB.
