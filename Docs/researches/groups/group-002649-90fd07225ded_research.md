## `sources/bpf-next/drivers/net/ethernet/sfc/tc_bindings.c`
- Purpose: TC entry/binding glue for the Solarflare/Xilinx/AMD `sfc` driver. It maps Linux `flow_block` / flower callbacks onto driver TC handlers and tracks active bindings in `efx->tc->block_list`.
- Important symbols: `struct efx_tc_block_binding` stores `efx`, optional representor `efv`, target `otherdev`, and `flow_block`. `efx_tc_setup()` is the `.ndo_setup_tc` entry point. `efx_tc_indr_setup_cb()` handles indirect blocks.
- Dependencies: relies on `efx_tc_flower()` from `tc.h`, indirect/unbind helpers from the TC flower framework, and `efx_tc_unregister_egdev()` from encap support for netdev unregister handling.
- Integration role: direct ingress binds use `efx_tc_setup_block()`, indirect binds use `flow_indr_block_cb_alloc()`, and netdevice events trigger egress-device cleanup on `NETDEV_UNREGISTER`.
- Risks: binding lookup is only by `otherdev`, so assumptions about uniqueness of device-to-block association matter. Unbind paths intentionally tolerate teardown races and may return `-ENOENT` for already-removed state.
- Study notes: the ingress/egress policy is strict. Indirect egress is only considered for OVS-like cases, then explicitly rejected for OVS master ports here; follow callers before assuming any supported topology.

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_bindings.h`
- Purpose: public declarations for TC block binding/setup pieces, gated by `CONFIG_SFC_SRIOV`.
- Important symbols: declares `efx_tc_setup()`, `efx_tc_setup_block()`, `efx_tc_indr_setup_cb()`, `efx_tc_block_unbind()`, and `efx_tc_netdev_event()`.
- Dependencies: includes `net_driver.h`; only includes queue-disc types when SR-IOV support is enabled.
- Integration role: provides the feature boundary so non-SR-IOV builds compile with a stub `efx_tc_netdev_event()` returning `NOTIFY_DONE`.
- Risks: the header exposes only a partial stub in the `#else` branch; other users must also be SR-IOV-gated or they will miss prototypes.
- Study notes: this file shows that TC offload support here is treated as an SR-IOV-associated feature, not universally available for all `sfc` builds.

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_conntrack.c`
- Purpose: implements conntrack offload state for MAE-backed TC rules, including zone registration, exact-match parsing, NAT metadata extraction, hardware insertion/removal, and stats.
- Important symbols: two `rhashtable`s (`ct_zone_ht`, `ct_ht`), `efx_tc_ct_parse_match()` for validating supported dissector keys, `efx_tc_ct_mangle()` for NAT/SNAT/DNAT extraction, `efx_tc_ct_replace/destroy/stats()`, and zone lifecycle via `efx_tc_ct_register_zone()` / `efx_tc_ct_unregister_zone()`.
- Dependencies: uses TC flower APIs, `nf_flow_table_offload_add_cb()/del_cb()`, MAE operations (`efx_mae_insert_ct`, `efx_mae_remove_ct`), and counter helpers from `tc_counters`.
- Integration role: attaches a flowtable callback per conntrack zone so netfilter flowtable events become hardware CT entries, with one `efx_tc_ct_entry` per `tc->cookie`.
- Risks: parsing is intentionally narrow: only exact-match IPv4/IPv6 + TCP/UDP + ports + limited TCP flags + CT metadata mark. Labels, IPv6 NAT, mixed SNAT/DNAT mangles, and broader action sets are rejected. Removal depends on RCU grace periods to avoid counter use-after-free.
- Study notes: the key layout of `efx_tc_ct_entry` is significant because `efx_tc_ct_ht_params.key_len = offsetof(..., linkage)` hashes the leading fields as the object identity. Also note teardown paths distinguish init-failure destroy from normal fini.

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_conntrack.h`
- Purpose: SR-IOV-gated conntrack data model and API declarations.
- Important symbols: `struct efx_tc_ct_zone` holds zone id, flowtable pointer, refcount, mutex, and list of CT entries; `struct efx_tc_ct_entry` carries cookie, 5-tuple-ish keys, NAT result fields, mark, counter, and zone linkage.
- Dependencies: includes `linux/refcount.h`, `nf_flow_table.h`, and `net_driver.h`.
- Integration role: defines the storage contract shared by conntrack implementation and any TC/MAE call sites.
- Risks: no non-SR-IOV stubs are provided beyond the whole block disappearing, so callers must be guarded appropriately.
- Study notes: `efx_tc_ct_entry` stores both IPv4 and IPv6 forms in one struct; actual lookup key semantics come from field ordering in the `.c` file, not from comments here.

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_counters.c`
- Purpose: manages MAE hardware counters, cookie-to-counter mappings, streamed counter RX handling, and side effects such as neighbour refresh for encapsulation users.
- Important symbols: `counter_id_ht` maps TC cookie to `efx_tc_counter_index`; `counter_ht` maps firmware counter ids to live counters. Allocation/release is via `efx_tc_flower_allocate_counter()` / `efx_tc_flower_release_counter()`. `efx_tc_rx()` parses special counter packets on a dedicated channel.
- Dependencies: MAE interfaces (`efx_mae_allocate/free/start/stop_counters`), counter format macros in `mae_counter_format.h`, RX queue/channel infrastructure, and encap action structures (`act->encap_md`).
- Integration role: supplies counter objects to flower and conntrack code, updates them asynchronously from hardware packets, and pokes neighbour tables when encapsulated traffic shows recent use.
- Risks: correctness depends on RCU plus generation counters. Old in-flight updates for reused firmware ids are filtered by signed generation comparison, but teardown comments explicitly note limits. Counter destroy/free paths assume users lists are empty and flush pending work.
- Study notes: version 1 packets are AR-only; version 2 carries AR/CT/OR via a packetiser header. CT counters are treated specially as “last used” markers rather than byte accumulators.

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_counters.h`
- Purpose: counter types, structs, and exported APIs for MAE counter support.
- Important symbols: `enum efx_tc_counter_type` mirrors firmware `MAE_COUNTER_TYPE_*`; `struct efx_tc_counter` stores firmware id, type, stats, generation, work item, and user list; `struct efx_tc_counter_index` is the refcounted cookie mapping.
- Dependencies: `mcdi_pcol.h` provides MAE type constants; `net_driver.h` supplies driver structs.
- Integration role: shared contract between counter management, conntrack, encap, and any flower-rule code using action counters.
- Risks: lifetime is nontrivial; users need to respect refcount and RCU assumptions baked into the `.c` implementation.
- Study notes: `extern const struct efx_channel_type efx_tc_channel_type;` indicates counter streaming is plumbed as a dedicated RX-capable driver channel.

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_encap_actions.c`
- Purpose: offloaded tunnel-encapsulation metadata management, neighbour binding/tracking, tunnel header synthesis, and live updates when neighbour state changes.
- Important symbols: `efx_bind_neigh()` resolves route/neighbour and interns a `struct efx_neigh_binder`; `efx_gen_encap_header()` builds Ethernet/IP/UDP/VXLAN/Geneve headers; `efx_tc_flower_create_encap_md()` allocates shared encap metadata; `efx_neigh_event()` reacts to `NETEVENT_NEIGH_UPDATE`.
- Dependencies: TC tunnel-key actions, routing/neighbour APIs, VXLAN/Geneve headers, MAE encap programming calls, and representor / m-port helpers from other TC code.
- Integration role: multiple rules/action-sets can share one encap object keyed by tunnel parameters; that object is linked to one neighbour binder so link-layer changes can force MAE header/rule updates or fallback behavior.
- Risks: support is deliberately narrow: only supported tunnel device types, no Geneve options, and device must map to a switch-visible egress m-port. Unregister of an egress device marks neighbour binders as dying and can force action fallback. Lifetime/refcount/RCU interplay is dense.
- Study notes: `efx_tc_update_encap()` first redirects dependent rules to fallback before rewriting encap metadata, then re-enables rule use if the new neighbour/header is valid. That two-phase update is central to avoiding transient bad encapsulation.

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_encap_actions.h`
- Purpose: declarations and data structures for neighbour-bound encapsulation offload.
- Important symbols: `struct efx_neigh_binder` tracks netns, resolved L2 address, TTL, egress device, validity, users, and work item; `struct efx_tc_encap_action` stores tunnel key, synthesized header, target m-port, neighbour link, users, refcount, and firmware id.
- Dependencies: `tc_tunnel_key.h`, `refcount.h`, and `net_driver.h`.
- Integration role: defines the shared objects used by flower action-set code, counter refresh work, and netevent/netdev unregister paths.
- Risks: non-SR-IOV builds only get a stub `efx_tc_netevent_event()`. Callers must not assume encap APIs exist unless similarly gated.
- Study notes: `EFX_TC_MAX_ENCAP_HDR` is a driver-chosen limit rather than a protocol ABI guarantee; hardware currently allows 126 bytes per comment.

## `sources/bpf-next/drivers/net/ethernet/sfc/tx.c`
- Purpose: main transmit datapath for `sfc`, covering copybreak, optional PIO fast path, DMA mapping, GSO/TSO dispatch, XDP TX, queue flow control, and TX completion of single-buffer events.
- Important symbols: `__efx_enqueue_skb()` is the core SKB enqueue path; `efx_tx_maybe_stop_queue()` handles stop/wake thresholds; `efx_xdp_tx_buffers()` is the XDP TX entry; `efx_hard_start_xmit()` is the netdev xmit hook.
- Dependencies: shared queue/ring helpers from `tx_common`, NIC ops (`efx_nic_push_buffers`, `efx_nic_tx_is_empty`), TSO helpers (`efx_enqueue_skb_tso`, `efx_ef10_tx_tso_desc`), and optional PTP timestamp transmit path.
- Integration role: selects among TSO, PIO, copy, and generic DMA-mapped transmission, updates queue accounting, and coordinates per-channel `xmit_more` doorbell behavior across all TX queues in a channel.
- Risks: queue stop/start logic is race-sensitive and uses barriers around stale/fresh read counters. PIO is only safe when all sibling TX queues are empty. Error paths must unwind partially built descriptors correctly.
- Study notes: the `EFX_USE_PIO` sections are compile-time optional. XDP TX can either use dedicated queues or borrow netstack queues, which changes locking and stop/wake behavior.

## `sources/bpf-next/drivers/net/ethernet/sfc/tx.h`
- Purpose: small internal TX declarations and checksum-offload queue-type selection.
- Important symbols: `efx_tx_csum_type_skb()` maps SKB checksum/encapsulation state to `EFX_TXQ_TYPE_*` bits for queue selection.
- Dependencies: relies on SKB checksum metadata and queue-type constants defined elsewhere in the driver.
- Integration role: used by `efx_hard_start_xmit()` to choose the correct TX queue/offload capability.
- Risks: logic assumes only IPv4/IPv6 checksum cases are exposed via advertised features; unexpected SKB shapes are not deeply validated.
- Study notes: encapsulated GSO with outer UDP tunnel checksum can require both outer and inner checksum offload queues.

## `sources/bpf-next/drivers/net/ethernet/sfc/tx_common.c`
- Purpose: common TX ring lifecycle, completion, DMA mapping, rollback, and software TSO fallback helpers shared by the main TX path.
- Important symbols: queue lifecycle (`efx_probe_tx_queue`, `efx_init_tx_queue`, `efx_fini_tx_queue`, `efx_remove_tx_queue`), completion helpers (`efx_dequeue_buffer`, `efx_xmit_done`, `efx_xmit_done_check_empty`), mapping helpers (`efx_tx_map_chunk`, `efx_tx_map_data`), and `efx_tx_tso_fallback()`.
- Dependencies: DMA APIs, driver NIC ops for TX ring setup/removal, PTP timestamp helpers, and `skb_gso_segment()` for software fallback.
- Integration role: this is the ring/accounting substrate under `tx.c` and `tx_tso.c`.
- Risks: DMA mapping of fragments can fail mid-packet; callers rely on `efx_enqueue_unwind()` plus careful ownership placement in the final descriptor. Completion path restarts stopped queues based on fill level after barriers.
- Study notes: the final descriptor of each mapped fragment carries the unmap responsibility, and only the final fragment of the packet carries the `skb` ownership for completion.

## `sources/bpf-next/drivers/net/ethernet/sfc/tx_common.h`
- Purpose: shared TX helper declarations and a small inline buffer-state predicate.
- Important symbols: `efx_tx_buffer_in_use()`, enqueue unwind/mapping APIs, completion APIs, and `extern bool efx_separate_tx_channels`.
- Dependencies: types from the rest of the driver.
- Integration role: interface layer between TX producers (`tx.c`, `tx_tso.c`) and common ring code.
- Risks: minimal here; real invariants live in the `.c` file.
- Study notes: `efx_tx_buffer_in_use()` treats option descriptors as in-use even with zero `len`, which matters for completion/error handling.

## `sources/bpf-next/drivers/net/ethernet/sfc/tx_tso.c`
- Purpose: legacy “TSOv1” segmentation path, emitting option descriptors plus mapped header/payload fragments when firmware supports the older TSO mechanism.
- Important symbols: `struct tso_state` tracks segmentation progress; `tso_start()`, `tso_get_fragment()`, `tso_start_new_packet()`, `tso_fill_packet_with_fragment()`, and public `efx_enqueue_skb_tso()`.
- Dependencies: TX queue helpers from `tx.h`, driver-specific descriptor macros, DMA APIs, and TCP/IP header parsing from SKB helpers.
- Integration role: used by `__efx_enqueue_skb()` when `tx_queue->tso_version == 1`; otherwise other paths handle TSO or software fallback.
- Risks: relies on many packet shape assumptions validated mostly with `EFX_WARN_ON_*` rather than hard rejects. Partial DMA mapping cleanup on failure is delicate. Only TCP over IPv4/IPv6 is supported.
- Study notes: each new segment begins with an option descriptor carrying TCP flags, IP ID, and sequence number, followed by a header descriptor; the final segment takes ownership of the header DMA unmap.

## `sources/bpf-next/drivers/net/ethernet/sfc/workarounds.h`
- Purpose: simple hardware-workaround macros for EF10-family devices.
- Important symbols: `EFX_WORKAROUND_EF10`, `EFX_WORKAROUND_35388`, and `EFX_EF10_WORKAROUND_61265`.
- Dependencies: expects `efx_nic_rev()` and `struct efx_ef10_nic_data` fields in `efx->nic_data`.
- Integration role: compile-time/lightweight policy layer for per-revision behavior elsewhere in the driver.
- Risks: pure macro access; misuse on the wrong NIC type or without correct `nic_data` layout would be unsafe.
- Study notes: only bug IDs and terse comments are present here; the real behavioral effect must be traced at call sites.

## `sources/bpf-next/drivers/net/ethernet/sgi/Kconfig`
- Purpose: Kconfig menu for SGI Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_SGI` is the vendor gate; `SGI_IOC3_ETH` is a bool depending on `PCI && SGI_MFD_IOC3`; `SGI_O2MACE_ETH` is a tristate depending on `SGI_IP32=y`.
- Dependencies: selects `CRC16`, `CRC32`, and `MII` for IOC3.
- Integration role: controls whether `ioc3-eth.o` and `meth.o` are built.
- Risks: `SGI_O2MACE_ETH` depends on `SGI_IP32=y`, not `m`, so it is tightly coupled to that platform build mode.
- Study notes: vendor menu says answering `N` only skips subquestions; it does not itself change kernel behavior unless child configs would have been selected.

## `sources/bpf-next/drivers/net/ethernet/sgi/Makefile`
- Purpose: build wiring for SGI drivers.
- Important symbols/configuration: `obj-$(CONFIG_SGI_O2MACE_ETH) += meth.o`, `obj-$(CONFIG_SGI_IOC3_ETH) += ioc3-eth.o`.
- Dependencies: direct mapping from Kconfig symbols to objects.
- Integration role: confirms `meth` can be modular/tristate while `ioc3-eth` follows a bool config.
- Risks: none beyond config/build coupling.
- Study notes: useful as the shortest confirmation of which source file implements which Kconfig symbol.

## `sources/bpf-next/drivers/net/ethernet/sgi/ioc3-eth.c`
- Purpose: full SGI IOC3 Ethernet driver: probe/remove, MAC retrieval from NVMEM, RX/TX ring management, MDIO/MII, interrupt handling, multicast/promisc setup, and ethtool/ioctl support.
- Important symbols: `struct ioc3_private` holds MMIO regs, coherent rings, SKB arrays, indices, MII state, and timer. Probe path uses `ioc3eth_get_mac_addr()` with CRC validation of a 1-wire PROM. Core data paths are `ioc3_rx()` and `ioc3_start_xmit()`.
- Dependencies: platform device resources, `nvmem` API, IOC3 register definitions from `<asm/sn/ioc3.h>`, MII helpers, DMA APIs, and SGI bridge/XTalk-specific mapping helpers.
- Integration role: classic platform netdev driver with timer-based link/media updates and explicit ring programming into IOC3 hardware.
- Risks: several busy-wait loops on MDIO registers; RX/TX error recovery fully resets hardware and rings. TX path has split-DMA handling when data crosses a 16KB-ish boundary; the second mapping code passes `s1` as length for `d2`, which is worth auditing closely. `dev->features` and `hw_features` are not identical (`RXCSUM` only in `hw_features`).
- Study notes: receive checksum support is reconstructed in software from IOC3’s partial checksum result and only marks packets `CHECKSUM_UNNECESSARY` for IPv4 TCP/UDP non-fragments. MAC address is sourced from an external NVMEM device, not PCI config or device tree property.

## `sources/bpf-next/drivers/net/ethernet/sgi/meth.c`
- Purpose: SGI O2/MACE Ethernet platform driver, with private DMA rings, PHY probing over MACE MDIO, interrupt-driven RX/TX, timeout/reset handling, and multicast/promisc configuration.
- Important symbols: `struct meth_private` stores TX/RX rings and DMA addresses, `mac_ctrl`/`dma_ctrl`, PHY address, and lock. `meth_reset()`, `meth_open()`, `meth_rx()`, `meth_tx_cleanup()`, and `meth_tx()` are the operational core.
- Dependencies: MACE hardware globals/registers from SGI IP32 headers, DMA mapping APIs, platform IRQs, and definitions in `meth.h`.
- Integration role: manages a fixed-size descriptor-based TX ring and RX FIFO-style DMA ring for the built-in O2 Ethernet block.
- Risks: RX path temporarily disables RX interrupts while draining. TX preparation maps page-backed regions but the visible cleanup path only frees SKBs/rings; whether all DMA mappings are symmetrically unmapped needs auditing, especially in `meth_tx_1page_prepare()` / `meth_tx_2page_prepare()`. Some code/comments indicate historical uncertainty about hardware semantics.
- Study notes: link mode is re-derived from MII advertising/partner registers rather than generic phylib. Multicast filtering uses a 64-bit CRC hash table and switches to accept-all-multicast above `METH_MCF_LIMIT`.

## `sources/bpf-next/drivers/net/ethernet/sgi/meth.h`
- Purpose: hardware-facing constants and packet/ring structure layouts for the SGI MACE Ethernet driver.
- Important symbols: `tx_packet`, `tx_packet_hdr`, `tx_cat_ptr`, `rx_status_vector`, `rx_packet`, ring-size constants, MAC/DMA/interrupt bit definitions, PHY IDs, and helper macro `ADVANCE_RX_PTR`.
- Dependencies: consumed directly by `meth.c`.
- Integration role: encodes the on-ring format and register bit ABI between driver and hardware.
- Risks: heavy use of C bitfields/unions for hardware layout can be compiler/endianness sensitive; the code assumes the target platform/compiler matches the hardware definition.
- Study notes: comments are valuable here because many fields are only partially understood by the driver author; keep them when tracing descriptor construction.

## `sources/bpf-next/drivers/net/ethernet/silan/Kconfig`
- Purpose: Kconfig menu for Silan Ethernet support.
- Important symbols/configuration: `NET_VENDOR_SILAN` vendor gate and `SC92031` tristate for the Silan SC92031 PCI Fast Ethernet driver.
- Dependencies: `SC92031` depends on `PCI` and selects `CRC32`.
- Integration role: controls build of `sc92031.o`.
- Risks: none in code terms.
- Study notes: help text notes the chip is sometimes marketed as “Rsltek 8139D”, which explains some register-model resemblance in the driver.

## `sources/bpf-next/drivers/net/ethernet/silan/Makefile`
- Purpose: build wiring for Silan network drivers.
- Important symbols/configuration: `obj-$(CONFIG_SC92031) += sc92031.o`.
- Dependencies: direct Kconfig-to-object mapping.
- Integration role: single-driver subtree.
- Risks: none.
- Study notes: minimal but confirms there is no shared helper object in this directory.

## `sources/bpf-next/drivers/net/ethernet/silan/sc92031.c`
- Purpose: PCI Ethernet driver for the Silan SC92031, handling RX ring buffer DMA, TX via four bounce-buffer descriptors, MDIO/MII access, interrupt/tasklet split processing, ethtool, WOL, and suspend/resume.
- Important symbols: `struct sc92031_priv` stores DMA rings/buffers, head/tail indices, cached register state, tasklet, and stats. Core internals are `_sc92031_reset()`, `_sc92031_check_media()`, `_sc92031_rx_tasklet()`, `_sc92031_tx_tasklet()`, and `sc92031_start_xmit()`.
- Dependencies: PCI APIs, DMA coherent memory, MII register definitions/helpers, tasklets, and netdev/ethtool infrastructure.
- Integration role: probe maps BARs, extracts MAC from device registers, registers a netdev, and defers most interrupt work to a tasklet while hard-masking device interrupts.
- Risks: many semantics are labeled guessed or inherited from vendor code, especially media configuration, WOL flags, and some ethtool set-link logic. RX uses a raw coherent circular buffer with manual physical-address arithmetic; wrap/length mistakes would be hard to debug. TX checksum offload is emulated by `skb_copy_and_csum_dev()` into bounce buffers rather than real hardware scatter/gather checksum offload.
- Study notes: locking comments at the top are important. The driver carefully separates “must hold `priv->lock`” helpers via `_sc92031_*` naming. Interrupt masking plus `tasklet_disable()` is the main quiescing mechanism for stop/suspend/timeout/reset paths.

## `sources/bpf-next/drivers/net/ethernet/sis/Kconfig`
- Purpose: Kconfig menu for SiS Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_SIS` gate; `SIS900` and `SIS190` tristates, both depending on `PCI && HAS_IOPORT` and selecting `CRC32` and `MII`.
- Dependencies: standard PCI/MII/Kconfig plumbing.
- Integration role: controls inclusion of `sis900.o` and `sis190.o`.
- Risks: none from the visible file.
- Study notes: this work item only includes the config/build stubs, not the actual SiS driver implementations.

## `sources/bpf-next/drivers/net/ethernet/sis/Makefile`
- Purpose: build wiring for SiS drivers.
- Important symbols/configuration: `obj-$(CONFIG_SIS190) += sis190.o`, `obj-$(CONFIG_SIS900) += sis900.o`.
- Dependencies: direct mapping from Kconfig symbols.
- Integration role: confirms two separate driver objects under the SiS vendor subtree.
- Risks: none.
- Study notes: since the corresponding `.c` files are not present in this prompt, this is only useful for build integration context.
