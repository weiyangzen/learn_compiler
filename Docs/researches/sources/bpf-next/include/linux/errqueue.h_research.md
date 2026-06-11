# Research: sources/bpf-next/include/linux/errqueue.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/errqueue.h`
Socket extended-error queue skb control-block layout. `struct sock_exterr_skb` overlays `skb->cb` with either IPv4 or IPv6 header scratch (`inet_skb_parm` / `inet6_skb_parm`), a `sock_extended_err`, address offset, port, and a one-bit `opt_stats` flag; `SKB_EXT_ERR()` is the typed accessor. Integration is networking error-queue generation/consumption for ancillary error reporting. Dependencies are protocol-specific header parameter structs and the UAPI errqueue ABI. Risk is classic skb control-buffer fragility: multiple layers must agree on the overlay.
