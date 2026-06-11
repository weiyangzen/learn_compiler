# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_main.c

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_main.c`
- Purpose: top-level module/ULD registration and Linux socket/TLS TOE integration for `chtls`.
- Important symbols: `cdev_list` and notifier machinery track active TOE devices and listener lifecycle; `chtls_uld_add()` allocates per-adapter state; `chtls_uld_rx_handler()` dispatches incoming CPLs and packets; `chtls_setsockopt()`/`chtls_getsockopt()` expose TLS configuration; `chtls_init_ulp_ops()` clones and overrides `tcp_prot`/`tcpv6_prot`.
- Dependencies: CXGB4 ULD registration, Linux TLS TOE registration, `chtls_handlers[]`, and request-socket ops built in `chtls_cm.h`.
- Integration role: this is the module entry/exit point and the bridge between CXGB4 firmware events, Linux TLS TOE device registration, and per-socket protocol overrides.
- Risks: `do_chtls_getsockopt()` returns only a minimal `tls_crypto_info` shell, not actual active parameters; `copy_gl_to_skb_pkt()` synthesizes a `cpl_pass_accept_req`-shaped skb and depends on exact packet layout assumptions; detach handling relies on kref/device release rather than explicit per-socket shutdown here.
- Study notes: the module has two external faces: as a CXGB4 ULD (`chtls_uld_info`) and as a Linux TLS TOE device (`tls_toe_device` inside `struct chtls_dev`).
