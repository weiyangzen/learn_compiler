## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/sge.c`
Implements the VF Scatter Gather Engine datapath: TX/RX queue mechanics, DMA mapping, NAPI receive polling, interrupt entry points, periodic maintenance, and queue allocation/free.

- Important queue-state symbols are `tx_sw_desc`, `rx_sw_desc`, `sge_txq`/`sge_fl` helpers like `txq_avail()`, `fl_cap()`, `reclaimable()`, and the low-bit RX DMA flags `RX_LARGE_BUF`/`RX_UNMAPPED_BUF`.
- TX path centers on `t4vf_eth_xmit()`: validates packet size, picks queue from `skb_get_queue_mapping()`, reclaims completed descriptors, maps DMA via `map_skb()`, builds firmware/CPL work requests, writes SGLs with `write_sgl()`, and rings the queue with `ring_tx_db()`.
- RX path centers on `process_responses()` and `t4vf_ethrx_handler()`: decodes response types, assembles `pkt_gl` from free-list buffers, does GRO via `do_gro()`, or builds an skb with `t4vf_pktgl_to_skb()`.
- Queue provisioning is split between `t4vf_sge_alloc_rxq()` and `t4vf_sge_alloc_eth_txq()`, which allocate coherent rings, issue `FW_IQ_CMD`/`FW_EQ_ETH_CMD`, compute BAR2 doorbell addresses, and prefill RX free lists.
- Interrupt integration is via NAPI (`napi_rx_handler()`), direct MSI-X handler (`t4vf_sge_intr_msix()`), shared MSI forwarding queue (`process_intrq()`), and top-level selector `t4vf_intr_handler()`.
- Chip-specific dependencies are pervasive: T4 vs T5/T6 doorbell formats, BAR2 support, FL doorbell encoding, LSO length fields, and congestion threshold decoding.
- Main risks are descriptor wraparound correctness, mixed ownership of RX pages, ordering barriers around doorbells, and the deliberate early `skb_orphan()`/delayed TX completion model that trades accounting purity for throughput.
- Study notes: track the queue invariants `pidx/cidx/in_use`, free-list `avail/pend_cred`, response-queue `gen/offset`, and the “leave one EQ unit empty” rule that prevents PIDX/CIDX aliasing.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_common.h`
Shared VF-driver contract header: chip/version macros, adapter parameter models, link/RSS/VF resource state, mailbox helpers, and exported low-level function prototypes.

- Defines chip identity helpers (`CHELSIO_CHIP_CODE`, `CHELSIO_CHIP_VERSION`, `is_t4()`), which gate many runtime branches elsewhere.
- `link_config` is the main port-state structure: capabilities, speed, pause, FEC, autoneg, link status, and link-down reason.
- `sge_params`, `vf_resources`, `rss_params`, `adapter_params`, and `arch_specific_params` are the persistent configuration/state containers populated by firmware queries in `t4vf_hw.c`.
- Mailbox support is surfaced through `t4vf_wr_mbox_core()`, plus sleep/non-sleep wrappers `t4vf_wr_mbox()` and `t4vf_wr_mbox_ns()`.
- Exposes driver-wide services for queue register lookup, VI/port control, MAC filter programming, RSS configuration, statistics collection, and queue teardown.
- Depends on PF/common Chelsio headers `t4_hw.h` and `t4fw_api.h`, then pulls in `adapter.h`, so it is the bridge between common firmware ABI and Linux driver-private types.
- Risk area: many structures mirror firmware ABI and register layouts; any mismatch in capability width, queue-ID semantics, or endian handling would corrupt higher layers.
- Study notes: this file is the index of the VF subsystem; use it to map which state is firmware-derived versus Linux-only bookkeeping.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_defs.h`
Defines the VF-visible register map and module-slice layout constants for Chelsio T4/T5/T6 virtual functions.

- Establishes VF base-address windows for SGE, MPS, PL, mailbox data, and CIM, with overall VF register map bounds.
- `T4VF_MOD_MAP(...)` expands to enum constants describing how PF modules are projected into VF address space.
- Important per-module register offsets include `SGE_VF_KDOORBELL`, `SGE_VF_GTS`, `PL_VF_WHOAMI`, and mailbox control/status offsets.
- Enforces a compile-time ABI assumption that `T4VF_MBDATA_BASE_ADDR` matches `CIM_PF_MAILBOX_DATA_A`.
- Mailbox data sizing is encoded by `NUM_CIM_VF_MAILBOX_DATA_INSTANCES`, `T4VF_MBDATA_FIRST`, and `T4VF_MBDATA_LAST`.
- Integration role: consumed by low-level mailbox and queue-doorbell code in `t4vf_hw.c` and `sge.c`.
- Risks are almost entirely ABI/regmap related: wrong offsets would break register accesses silently and could be chip-generation sensitive (`T6VF_MBDATA_BASE_ADDR` differs).
- Study notes: treat this as the VF hardware address-space contract rather than logic; it matters when tracing register reads/writes.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_hw.c`
Implements VF-side hardware/firmware control plane: mailbox transport, adapter discovery, queue/BAR2 geometry queries, RSS/VI/MAC programming, stats reads, and firmware event handling.

- `t4vf_wr_mbox_core()` is the core primitive: serializes access with `mbox_lock` plus a wait list, writes mailbox payloads, transfers ownership to firmware, polls for completion, logs commands, and returns firmware error codes as negative errno-style values.
- Adapter bring-up uses `t4vf_wait_dev_ready()` and `t4vf_prep_adapter()` to identify chip generation, default parameters, doorbell format, and MPS TCAM size.
- Parameter discovery functions (`t4vf_get_sge_params()`, `t4vf_get_vpd_params()`, `t4vf_get_dev_params()`, `t4vf_get_rss_glb_config()`, `t4vf_get_vfres()`) translate firmware/register values into `adapter->params`.
- Link/port management is split between initial setup `t4vf_port_init()`, live refresh `t4vf_update_port_info()`, and asynchronous firmware reply processing `t4vf_handle_fw_rpl()`/`t4vf_handle_get_port_info()`.
- Configuration/control entry points include VI alloc/free/enable, Rx mode changes, RSS table programming, MAC exact/hash filter management, and queue frees (`t4vf_iq_free()`, `t4vf_eth_eq_free()`).
- BAR2 queue-register math lives in `t4vf_bar2_sge_qregs()`, which determines whether “inferred queue ID” doorbells are usable.
- Risks: mailbox size/ownership rules vary by chip; old firmware fallback paths are explicitly handled for port caps and `SGE_CONTROL2`; several functions assume firmware ABI stability and correct endian conversion.
- Study notes: this file is the control-plane companion to `sge.c`; read mailbox code first, then parameter fetch, then link/event handling.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/Kconfig`
Kconfig menu for Chelsio inline crypto features.

- Top-level gate is `CHELSIO_INLINE_CRYPTO`, default `y`, and dependent on `CHELSIO_T4`.
- Subfeatures are `CRYPTO_DEV_CHELSIO_TLS` (`chtls`), `CHELSIO_IPSEC_INLINE` (`ch_ipsec`), and `CHELSIO_TLS_DEVICE` (`ch_ktls`).
- TLS options depend on kernel TLS infrastructure (`TLS`, `TLS_TOE`, `TLS_DEVICE`); IPsec depends on XFRM offload and ESP offload symbols.
- `CHELSIO_TLS_DEVICE` additionally selects `CRYPTO_LIB_AES`, reflecting an explicit crypto-library dependency.
- Integration role: build-time feature gating for the `inline_crypto/` subtree.
- Risk: Kconfig dependencies are strict; missing `TLS_DEVICE` or `XFRM_OFFLOAD` prevents compilation regardless of source presence.
- Study notes: useful for understanding which modules are intended for offload-at-netdev level versus TOE/TLS-specific paths.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/Makefile`
Build dispatcher for inline crypto subdirectories.

- Uses config-driven subdir inclusion: `chtls/`, `ch_ipsec/`, and `ch_ktls/`.
- No logic beyond wiring Kconfig symbols to object directories.
- Integration role: root aggregation point for inline crypto modules under Chelsio Ethernet drivers.
- Risk is minimal; incorrect symbol/object naming would simply omit a module from the build.
- Study notes: confirms the IPsec and kTLS code here are separate modules, not built into `cxgb4vf`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/Makefile`
Makefile for the inline IPsec module.

- Adds include paths to Chelsio Ethernet core (`drivers/net/ethernet/chelsio/cxgb4`) and Chelsio crypto code (`drivers/crypto/chelsio`).
- Builds `ch_ipsec.o` from a single object list member: `chcr_ipsec.o`.
- Integration role: indicates `chcr_ipsec.c` depends on symbols/types split across networking and crypto driver trees.
- Risk: this module is tightly coupled to header layout outside its local directory.
- Study notes: the extra include path to `drivers/crypto/chelsio` explains why `chcr_ipsec.h` can use CHCR key-context definitions.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.c`
Implements Chelsio T6 inline IPsec TX offload as a CXGB4 ULD and XFRM device offload provider.

- Registers a ULD via `ch_ipsec_uld_info` with state callbacks, TX handler, and `xfrmdev_ops`; module entry/exit call `cxgb4_register_uld()` / `cxgb4_unregister_uld()`.
- XFRM state admission is in `ch_ipsec_xfrm_add_state()`: only ESP AEAD, IPv4/IPv6, transport/tunnel mode, no encapsulation/compression/auth-only, `seqiv`, and crypto offload type are accepted.
- SA material is stored in `ipsec_sa_entry`; `ch_ipsec_setauthsize()` chooses HMAC truncation control bits, and `ch_ipsec_setkey()` extracts AES-GCM key/salt and computes GHASH subkey `H`.
- TX work request construction is layered through `calc_tx_sec_flits()`, `ch_ipsec_crypto_wreq()`, `copy_key_cpltx_pktxt()`, `copy_cpltx_pktxt()`, and optional `copy_esn_pktxt()` for ESN/AAD/IV handling.
- `ch_ipsec_xmit()` reuses cxgb4 TX helpers (`cxgb4_reclaim_completed_tx`, `cxgb4_map_skb`, `cxgb4_write_sgl`, `cxgb4_inline_tx_skb`, `cxgb4_ring_tx_db`) and writes into the standard Ethernet TX queue set.
- Dependencies span Linux XFRM/TLS-era crypto APIs, Chelsio ULD APIs, and the core cxgb4 SGE queue format; this is not standalone IPsec logic.
- Risks: state validation is strict but `ch_ipsec_setkey()` return is ignored by `ch_ipsec_xfrm_add_state()`, `sa_entry->hmac_ctrl` stores a possibly negative error, and only specific AES-GCM key/ICV sizes are supported.
- Study notes: this code only covers TX crypto offload plumbing; there is no inbound datapath here, and queue mechanics intentionally piggyback on existing cxgb4 TX infrastructure.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.h`
Local definitions for the inline IPsec module.

- Declares module identity strings and the per-device ULD context `ipsec_uld_ctx`.
- Defines the wire/work-request layout helpers `chcr_ipsec_req` and `chcr_ipsec_wr`, embedding ULP TX, immediate subcommand, secure CPL, and key context.
- `chcr_ipsec_aadiv` models the extra AAD/IV payload used for ESN handling.
- `ipsec_sa_entry` is the per-SA cached software context: HMAC control, ESN flag, key-context header, salt, encryption key material, and computed key-context length.
- Depends on cxgb4/t4/chcr headers for hardware message structs and crypto constants like `MAX_SALT` and `AES_MAX_KEY_SIZE`.
- Integration role: shared private ABI between `chcr_ipsec.c` helpers and the underlying Chelsio crypto message format.
- Risk: field packing and buffer sizing must stay aligned with hardware expectations; `key[2 * AES_MAX_KEY_SIZE]` assumes enough room for padded key plus GHASH state.
- Study notes: read this before `chcr_ipsec.c` to understand what parts of the work request are locally composed versus inherited from common headers.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/Makefile`
Makefile for the kTLS inline offload module.

- Adds the cxgb4 include path and builds `ch_ktls.o` from `chcr_ktls.o`.
- Integration role: mirrors the IPsec build pattern but without the extra crypto-driver include path.
- Risk is low; the main signal is that kTLS shares the Chelsio net driver core rather than the VF driver code shown above.
- Study notes: indicates `chcr_common.h` below is likely shared utility code for kTLS request construction.

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_common.h`
Small common helper header for Chelsio kTLS crypto work-request construction.

- Defines CHCR/TLS constants for salt size, key sizes, cipher/auth modes, CPL secure-PDU length, and protocol version selectors.
- `ktls_key_ctx` is the local key-context layout: header, salt, IV/auth field, and key/tag storage sized for AES-GCM.
- `FILL_KEY_CTX_HDR()` constructs the packed key-context header with validity, salt-present, and cipher/mac sizes.
- Inline helpers `chcr_copy_to_txd()`, `chcr_txq_avail()`, `chcr_txq_advance()`, `chcr_eth_txq_stop()`, `chcr_sgl_len()`, and `chcr_flits_to_desc()` encapsulate TX ring manipulation patterns.
- Depends on `cxgb4.h` for queue types and `SGE_MAX_WR_LEN`; the helpers assume the same ring/status-page layout used by the Chelsio Ethernet TX path.
- Integration role: abstracts a subset of queue arithmetic and copy/wrap logic for TLS offload code, paralleling patterns seen in `sge.c` and `chcr_ipsec.c`.
- Risks: wraparound copy logic in `chcr_copy_to_txd()` is subtle, and these helpers duplicate queue semantics found elsewhere, so divergence is a maintenance hazard.
- Study notes: this is a good compact reference for the descriptor-ring conventions used by the inline crypto transmit path.
