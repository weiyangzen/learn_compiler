## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.c`
- Purpose: Chelsio kTLS NIC offload ULD for transmit-side TLS record handling. It wires Linux `tlsdev_ops`/CXGB4 ULD callbacks to hardware connection setup, TCB programming, TLS record segmentation, and teardown.
- Important symbols: `chcr_ktls_dev_add()`/`chcr_ktls_dev_del()` manage per-socket offload state; `chcr_ktls_save_keys()` builds inline key context and GHASH subkey; `chcr_setup_connection()` plus `chcr_ktls_cpl_act_open_rpl()` establish a TP TCB; `chcr_init_tcb_fields()` and `chcr_ktls_xmit_tcb_cpls()` keep TP TCP state synchronized; `chcr_ktls_xmit_wr_complete()`, `chcr_ktls_xmit_wr_short()`, `chcr_ktls_tx_plaintxt()`, and `chcr_ktls_sw_fallback()` implement full-record, partial-record, plaintext-header, and software-encrypted send paths.
- Dependencies: Linux TLS TX record tracking (`tls_get_record`, `tls_encrypt_skb`, `tls_offload_context_tx`), CXGB4 TID/L2T/CLIP/SGE interfaces, AES helpers for GHASH-H derivation, and Chelsio CPL/ULPTX descriptor formats from included headers.
- Integration role: registered through `chcr_ktls_uld_info` as `CXGB4_ULD_KTLS`; `tx_handler` receives offloaded TX skbs, `rx_handler` only handles control replies (`CPL_ACT_OPEN_RPL`, `CPL_SET_TCB_RPL`), and `tls_dev_add`/`tls_dev_del` attach driver-private state into `TLS_DRIVER_STATE_SIZE_TX`.
- Risks: RX offload is explicitly unsupported; `chcr_ktls_save_keys()` only accepts `TLS_CIPHER_AES_GCM_128`; `chcr_ktls_check_tcp_options()` claims to allow timestamps but actually rejects every option except `NOP`; `chcr_ktls_xmit_tcb_cpls()` forgets to store the return value of one `chcr_write_cpl_set_tcb_ulp()` call for `TCB_RCV_WND_W`, which makes ring-pointer advancement easy to get wrong; open/init waits use fixed 30 second timeouts and rely on `open_state`/`pending_close` races being resolved correctly.
- Study notes: the file’s core idea is “use full AES-GCM only when the record tail is present; otherwise send partial pieces with AES-CTR and explicit IV construction.” Follow `tx_info->record_no`, `prev_seq`, and `tls_record_info` carefully when reading the data path.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.h`
- Purpose: private definitions for the Chelsio kTLS ULD.
- Important symbols: `struct chcr_ktls_info` is the per-offloaded-socket state carrier; `struct chcr_ktls_uld_ctx` is the per-adapter ULD context with `tid_list` xarray; constants such as `CHCR_KTLS_KEY_CTX_LEN`, `CHCR_KTLS_WR_SIZE`, and `FALLBACK` define descriptor sizing and fallback signaling.
- Dependencies: CXGB4 core headers (`cxgb4.h`, `t4_msg.h`, `t4_tcb.h`, `l2t.h`, `cxgb4_uld.h`, `clip_tbl.h`) and shared CHCR crypto definitions.
- Integration role: inline helpers `chcr_get_ktls_tx_info()`, `chcr_set_ktls_tx_info()`, and `chcr_get_first_rx_qid()` bridge Linux TLS per-socket driver storage with adapter-local ULD state.
- Risks: the TLS private state must fit inside `TLS_DRIVER_STATE_SIZE_TX`; all callers depend on the `tid == -1`/`atid == -1` sentinel convention; `FALLBACK` is a plain integer sentinel rather than an enum/error code.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/Makefile`
- Purpose: builds the Chelsio TLS inline TOE driver.
- Important configuration: `obj-$(CONFIG_CRYPTO_DEV_CHELSIO_TLS) += chtls.o`; the module is composed from `chtls_main.o`, `chtls_cm.o`, `chtls_io.o`, and `chtls_hw.o`.
- Dependencies: extra include paths pull in CXGB4 driver headers and Chelsio crypto headers outside this directory.
- Integration role: this is the build glue that turns the TLS TOE pieces into one kernel object when the config symbol is enabled.
- Study notes: the include-path choice shows this code is tightly coupled to both Chelsio Ethernet offload and Chelsio crypto internals.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls.h`
- Purpose: master shared header for the full `chtls` TLS TOE stack.
- Important symbols: it defines key-context bitfield macros, `struct chtls_dev` (adapter-global TLS TOE device), `struct chtls_sock` (per-socket offload state), `struct chtls_hws` (per-socket TLS hardware state), `struct tls_scmd`, and skb control-block layouts (`wr_skb_cb`, `blog_skb_cb`, `ulp_skb_cb`).
- Dependencies: heavy use of Linux crypto/TLS APIs plus Chelsio firmware/CPL headers and CHCR crypto support (`chcr_algo.h`, `chcr_core.h`, `chcr_crypto.h`).
- Integration role: all `.c` files in `chtls` share this ABI for connection state, key programming, WR chaining, TLS record metadata, and ULD dispatch.
- Risks: several TLS RX error macros appear typo-prone (`TLSRX_HDR_PKT_SPP_ERROR_V`, `TLSRX_HDR_PKT_MAC_ERROR_V/G` use inconsistent symbol names); skb `cb` overlays are extremely layout-sensitive; helpers like `csk_flag()` assume `sk_user_data` contains a valid inline-offload socket.
- Study notes: read `chtls_sock` together with `ulp_skb_cb`; most runtime behavior is encoded in flags, WR credit counters, and `tlshws` fields rather than in separate subsystems.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.c`
- Purpose: connection-management and receive-side CPL handling for `chtls`.
- Important symbols: `new_state[]` drives close transitions; `chtls_listen_start()`/`chtls_listen_stop()` manage offloaded listeners and STIDs; `chtls_pass_accept_req()` and `chtls_pass_establish()` implement passive-open creation; `chtls_recv_data()`, `chtls_recv_pdu()`, and `chtls_rx_hdr()` move plain/TLS payload into socket queues; `chtls_conn_cpl()` handles close/abort CPLs; `chtls_handlers[]` maps CPL opcodes to handlers.
- Dependencies: Linux socket/request_sock/TCP internals, routing and neighbor lookup, IPv4/IPv6 helpers, CXGB4 TID/STID/listener creation APIs, and the `chtls` private state model.
- Integration role: this is the main control-plane dispatcher beneath `chtls_main.c`’s ULD RX hook; it also overrides socket close/disconnect/shutdown semantics for offloaded sockets.
- Risks: many lifetime paths combine backlog delivery, listener teardown, orphaning, and TID/STID cleanup; `passive_reap_next` is reused for multiple meanings across child sockets; the code is sensitive to `sock_owned_by_user()` branching and delayed backlog execution.
- Study notes: follow the passive-open path in order: `PASS_ACCEPT_REQ` builds a child socket, `PASS_ACCEPT_RPL` sends hardware acceptance, `PASS_ESTABLISH` finishes TCP state and attaches the child to the parent accept queue.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.h`
- Purpose: shared CM/TCP-control definitions and helpers for `chtls`.
- Important symbols: TCB field macros (`TCB_ULP_*`, `TF_TLS_*`, `TF_RX_QUIESCE_*`), TX header sizing macros (`TX_HEADER_LEN`, `TX_TLSHDR_LEN`), deferred-SKB infrastructure, request-socket helpers, and WR queue helpers (`enqueue_wr`, `dequeue_wr`).
- Dependencies: Linux socket/request_sock definitions and the `chtls.h` skb control-block types.
- Integration role: provides the constants used by `chtls_cm.c`, `chtls_hw.c`, and `chtls_io.c` when constructing CPLs and manipulating offloaded socket queues.
- Risks: helper macros directly reinterpret `skb->cb`; any layout drift breaks multiple subsystems at once. `chtls_reqsk_free()` assumes the request-socket slab and listener references were set up exactly as expected.
- Study notes: this header is mostly “mechanics glue”; the most useful parts to trace are the WR queue helpers and the meaning of `ULPCB_FLAG_*`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_hw.c`
- Purpose: hardware-facing TLS key programming and TCB field update logic.
- Important symbols: `chtls_set_tcb_field()` and `chtls_set_tcb_field_rpl_skb()` build `CPL_SET_TCB_FIELD`; `chtls_init_kmap()`, `get_new_keyid()`, and `free_tls_keyid()` manage NIC key-memory slots; `chtls_key_info()` builds the key context including GHASH-H; `chtls_setkey()` writes the key into ULP memory and programs TLS-related TCB state.
- Dependencies: AES key expansion/encryption, Chelsio ULP memory-write formats, CXGB4 send path, and `chtls_sock` key-state fields.
- Integration role: invoked from `setsockopt(SOL_TLS, TLS_TX/TLS_RX, ...)` to move TLS secrets into hardware and turn on RX/TX TLS processing.
- Risks: only AES-GCM-128/256 are supported; `chtls_key_info()` zeroes the copied key buffer inside `csk->tlshws.crypto_info`, so later code cannot assume the plaintext key remains there; if key WR succeeds but a later TCB update fails, the code frees the software keyid but may already have partially programmed hardware state.
- Study notes: RX enablement order matters: program key memory, set keyid, set TLS flags in TCB, reset sequence number, then clear RX quiesce.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_io.c`
- Purpose: data-plane send/receive implementation for Chelsio TLS TOE sockets.
- Important symbols: `send_tx_flowc_wr()` emits flow-control WRs; `tls_copy_ivs()`, `tls_copy_tx_key()`, and `tls_tx_data_wr()` build TLS transmit WRs; `chtls_push_frames()` drains the socket TX queue into hardware; `chtls_sendmsg()` is the main TX entry point; `chtls_recvmsg()` and `chtls_pt_recvmsg()` implement plain and TLS-record-aware receive.
- Dependencies: Linux TCP send/receive machinery, skb fragment/page management, TLS per-record metadata, and `chtls_hw.c`’s key state.
- Integration role: this file replaces normal TCP socket I/O methods in `chtls_main.c`’s custom `proto`, translating stream operations into offloaded WR/CPL sequences.
- Risks: skb mutation is subtle, especially the temporary `nr_frags` adjustment for IV DSGL handling; WR-credit accounting is spread across immediate vs SGL paths; the TLS receive path queues a synthetic TLS header skb and payload skb separately and depends on matching `hdr_len`/`rcvpld` bookkeeping.
- Study notes: the TX path is easiest to follow as `sendmsg -> skb queueing -> chtls_tcp_push -> chtls_push_frames -> make_tx/make_tlstx_data_wr`. On RX, distinguish “TLS header skb” from “TLS payload skb”.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_main.c`
- Purpose: top-level module/ULD registration and Linux socket/TLS TOE integration for `chtls`.
- Important symbols: `cdev_list` and notifier machinery track active TOE devices and listener lifecycle; `chtls_uld_add()` allocates per-adapter state; `chtls_uld_rx_handler()` dispatches incoming CPLs and packets; `chtls_setsockopt()`/`chtls_getsockopt()` expose TLS configuration; `chtls_init_ulp_ops()` clones and overrides `tcp_prot`/`tcpv6_prot`.
- Dependencies: CXGB4 ULD registration, Linux TLS TOE registration, `chtls_handlers[]`, and request-socket ops built in `chtls_cm.h`.
- Integration role: this is the module entry/exit point and the bridge between CXGB4 firmware events, Linux TLS TOE device registration, and per-socket protocol overrides.
- Risks: `do_chtls_getsockopt()` returns only a minimal `tls_crypto_info` shell, not actual active parameters; `copy_gl_to_skb_pkt()` synthesizes a `cpl_pass_accept_req`-shaped skb and depends on exact packet layout assumptions; detach handling relies on kref/device release rather than explicit per-socket shutdown here.
- Study notes: the module has two external faces: as a CXGB4 ULD (`chtls_uld_info`) and as a Linux TLS TOE device (`tls_toe_device` inside `struct chtls_dev`).

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/Makefile`
- Purpose: builds the shared Chelsio helper library.
- Important configuration: `obj-$(CONFIG_CHELSIO_LIB) += libcxgb.o`; the library is split into `libcxgb_ppm.o` and `libcxgb_cm.o`.
- Dependencies: adds the sibling `cxgb4` directory to the include path.
- Integration role: this is reusable support code for multiple Chelsio consumers rather than a standalone driver.
- Study notes: the object split mirrors the code: one file for connection-management helpers, one for iSCSI PagePod management.

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.c`
- Purpose: common Chelsio connection-management helpers shared outside `chtls`.
- Important symbols: `cxgb_get_4tuple()` decodes local/peer IP and ports from `cpl_pass_accept_req`; `cxgb_find_route()` and `cxgb_find_route6()` resolve a route and verify that the egress device belongs to the Chelsio adapter set.
- Dependencies: IPv4/IPv6 routing, neighbor lookup, and `cxgb4_lld_info` port inventory.
- Integration role: utility layer for consumers that need CPL parsing and “is this route on our adapter?” validation without reimplementing routing logic.
- Risks: `cxgb_find_route()` leaks the route if `dst_neigh_lookup()` fails because it returns `NULL` without releasing `rt->dst`; callers must also supply an accurate `get_real_dev()` for stacked devices like VLANs.
- Study notes: the route helpers are conservative: they reject routes whose resolved device is not one of the adapter’s ports unless it is loopback.

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.h`
- Purpose: declarations and inline builders for common Chelsio CPL helpers.
- Important symbols: route/tuple APIs, `cxgb_is_neg_adv()`, MTU/window helpers (`cxgb_best_mtu()`, `cxgb_compute_wscale()`), and a set of skb constructors for `CPL_TID_RELEASE`, `CPL_CLOSE_CON_REQ`, `CPL_ABORT_REQ/RPL`, and `CPL_RX_DATA_ACK`.
- Dependencies: CXGB4, CPL message layouts, `l2t`, and Linux TCP/IP structs.
- Integration role: provides small reusable primitives for higher-level Chelsio modules to construct control-plane messages with consistent formatting.
- Risks: the inline skb constructors assume the caller provided enough tailroom and the expected zeroed/empty skb state; misuse will silently corrupt packet layout.
- Study notes: this header is mostly thin wrappers around `INIT_TP_WR`, `OPCODE_TID`, and `set_wr_txq`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.c`
- Purpose: shared iSCSI PagePod Manager for Direct Data Placement resource allocation and DDP tag construction.
- Important symbols: `cxgbi_ppm_init()` builds the global/per-CPU allocation state; `cxgbi_ppm_ppods_reserve()` and `cxgbi_ppm_ppod_release()` allocate/free pagepod ranges; `cxgbi_ppm_make_ppod_hdr()` writes hardware pagepod headers; `ppm_get_cpu_entries()` and `ppm_get_entries()` implement per-CPU and global bitmap allocation.
- Dependencies: percpu memory, bitmaps, krefs, vmalloc, and the tag/pagepod format defined in `libcxgb_ppm.h`.
- Integration role: centralized allocator for DDP-capable consumers that need stable pagepod indices, colors, and tags mapped onto hardware memory.
- Risks: the allocator splits indices between per-CPU and shared pools, so off-by-one errors in `pool_rsvd`, `base_idx`, or bitmap sizing would corrupt global allocation state; the EDRAM-contiguity check is strict and the “reserve 1 ppod in bitmap” DDR boundary handling is non-obvious.
- Study notes: the key abstraction is “software index -> hardware pagepod index + color -> DDP tag”. Read `ppm_mark_entries()` and `cxgbi_ppm_make_ddp_tag()` together.

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.h`
- Purpose: public definitions for Chelsio PagePod/DDP tag management.
- Important symbols: `struct cxgbi_pagepod_hdr`, `struct cxgbi_pagepod`, `struct cxgbi_tag_format`, `struct cxgbi_ppm`, and helpers for DDP-tag classification/encoding/decoding (`cxgbi_ppm_is_ddp_tag`, `cxgbi_ppm_make_non_ddp_tag`, `cxgbi_ppm_ddp_tag_get_idx`, `cxgbi_ppm_ddp_tag_update_sw_bits`).
- Dependencies: Linux bitmap/net/scatterlist/vmalloc infrastructure.
- Integration role: defines the ABI used by `libcxgb_ppm.c` and its callers to reason about hardware pagepods, free bits, color bits, and per-transfer metadata.
- Risks: the bit layout is tightly packed into 32-bit tags with reserved top bits for page selection; any mismatch between `tagmask` programming and `tformat` interpretation breaks tag decode/encode symmetry.
- Study notes: `cxgbi_tagmask_check()` is the best entry point for understanding how the tag’s free/index/color/reserved fields are derived.

## `sources/bpf-next/drivers/net/ethernet/cirrus/Kconfig`
- Purpose: Kconfig menu for Cirrus Ethernet drivers.
- Important configuration: `NET_VENDOR_CIRRUS` gates the menu; individual drivers are `CS89x0_ISA`, `CS89x0_PLATFORM`, `EP93XX_ETH`, and `MAC89x0`; hidden symbol `CS89x0` is selected by ISA/platform variants.
- Dependencies: architecture and bus conditions are explicit (`ISA`, `ARM`, `MAC`, `HAS_IOPORT_MAP`, `COMPILE_TEST`, `!PPC32`, etc.); `EP93XX_ETH` selects `MII`; `CS89x0_ISA` selects `NETDEV_LEGACY_INIT`.
- Integration role: controls which Cirrus Ethernet drivers are offered and how the common `cs89x0` object is enabled.
- Risks: the shared `CS89x0` symbol is not user-facing, so enablement depends on the select chain being correct; platform/ISA mutual exclusion is encoded only by dependency logic.
- Study notes: this is conventional kernel config plumbing; the noteworthy part is the split between hidden chipset support and frontend bus-specific options.

## `sources/bpf-next/drivers/net/ethernet/cirrus/Makefile`
- Purpose: build rules for Cirrus Ethernet drivers.
- Important configuration: maps `CONFIG_CS89x0`, `CONFIG_EP93XX_ETH`, and `CONFIG_MAC89x0` to `cs89x0.o`, `ep93xx_eth.o`, and `mac89x0.o`.
- Dependencies: driven entirely by the Kconfig symbols from the sibling `Kconfig`.
- Integration role: minimal build glue for the Cirrus vendor subtree.
- Study notes: this directory is configuration-only in the provided subset; no implementation files were included here.
