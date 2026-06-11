## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.c`
- Purpose: PF-side SR-IOV/VIRTCHNL control plane for Intel `i40e`; it owns VF lifecycle, VF resource allocation, reset handling, VF<->PF message dispatch, and host-admin `ndo_set_vf_*` operations.
- Important symbols: `i40e_vc_process_vf_msg()` is the main opcode dispatcher; `i40e_reset_vf()` / `i40e_reset_all_vfs()` implement hardware reset sequencing; `i40e_alloc_vf_res()` / `i40e_free_vf_res()` manage VSI/queue/vector resources; `i40e_vc_get_vf_resources_msg()` performs capability negotiation; `i40e_ndo_set_vf_*()` exposes host-driven MAC/VLAN/bandwidth/link/trust/spoofchk configuration.
- Dependencies/config: heavily uses `virtchnl` structs/opcodes, PF/VF/VSI types from `i40e.h`, HMC queue-context programming, Admin Queue helpers such as `i40e_aq_send_msg_to_vf()`, PCI SR-IOV helpers, and direct register programming via `wr32/rd32/i40e_write_rx_ctl`.
- Integration role: this is the PF counterpart to the `iavf` VF driver; resource/capability messages, queue maps, RSS config, ADq channels, RDMA IRQ maps, and link/reset events defined here must match VF expectations exactly.
- Risks: dense state-bit protocol (`INIT`, `ACTIVE`, `RESETTING`, `RESOURCES_LOADED`, host-disable bits) plus sleep/poll loops makes races and partial-reset edge cases the main maintenance hazard; queue/VSI translation is especially tricky with ADq; many handlers intentionally return success for policy denials to avoid breaking VF protocol semantics.
- Study notes: trace the lifecycle `i40e_alloc_vfs()` -> `i40e_reset_all_vfs()` -> VF `GET_VF_RESOURCES` -> queue/IRQ config -> enable queues; separately trace host-admin paths (`ndo_set_vf_mac`, `ndo_set_vf_port_vlan`, `ndo_set_vf_link_state`) because they reuse the same reset/resource machinery.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.h`
- Purpose: public PF/VF virtualization header for `i40e`, declaring VF state/capability enums, the PF-owned `struct i40e_vf`, ADq channel bookkeeping, and exported PF-side virtchnl/SR-IOV entry points.
- Important symbols: `enum i40e_vf_states`, `enum i40e_vf_capabilities`, `struct i40evf_channel`, and `struct i40e_vf`; the VF struct carries negotiated caps, default MAC, port VLAN, queue counts, trust/spoof state, ADq/RDMA state, and cloud-filter bookkeeping.
- Dependencies/config: includes `<linux/avf/virtchnl.h>`, `<linux/netdevice.h>`, and `i40e_type.h`; defines protocol constants such as `I40E_MAX_VLANID`, `I40E_VIRTCHNL_SUPPORTED_QTYPES`, wait counts, and VLAN bit masks shared by PF control paths.
- Integration role: this header is the contract between the large PF implementation file and the rest of the `i40e` driver, especially netdev ops, SR-IOV setup, VFLR handling, and link/reset notification paths.
- Risks: many booleans and counters in `struct i40e_vf` are cross-coupled at runtime; any ABI-visible change to field semantics affects reset persistence, VF policy enforcement, and PF/VF message handling.
- Study notes: read this before the `.c` file; it provides the vocabulary for understanding which VF fields persist across reset versus which are recomputed from hardware allocation.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_xsk.c`
- Purpose: AF_XDP zero-copy support for `i40e`, including XSK pool attach/detach, zero-copy Rx buffer management, XDP execution, AF_XDP Tx emission, and queue wakeup/cleanup.
- Important symbols: `i40e_xsk_pool_setup()`, `i40e_clean_rx_irq_zc()`, `i40e_alloc_rx_buffers_zc()`, `i40e_run_xdp_zc()`, `i40e_clean_xdp_tx_irq()`, and `i40e_xsk_wakeup()`; `i40e_realloc_rx_xdp_bi()` swaps Rx software-ring layout between normal and XSK mode.
- Dependencies/config: depends on `xdp_sock_drv.h`, `bpf_trace.h`, `i40e_txrx_common.h`, XSK DMA mapping helpers, XDP redirect helpers, and driver queue-pair enable/disable hooks; `PKTS_PER_BATCH` batching is defined in the companion header.
- Integration role: plugs AF_XDP into normal `i40e` NAPI/Rx/Tx rings while reusing XDP rings for `XDP_TX`; it sits at the fast path boundary between NIC descriptors and XSK pool buffers.
- Risks: ring index wrap, partial multi-buffer packet assembly, and pool mode transitions while interface is running are the sensitive areas; zero-copy mode also has dual ownership rules (`xsk_buff_free`, `xdp_return_frame`, DMA sync) that are easy to break.
- Study notes: first follow pool enable/disable, then Rx path (`alloc buffers` -> `clean_rx_irq_zc` -> `run_xdp_zc` -> `handle_xdp_result_zc`), then Tx completion path; note the special `need_wakeup` behavior affecting return values and wakeup flags.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_xsk.h`
- Purpose: AF_XDP public interface for `i40e`.
- Important symbols: `PKTS_PER_BATCH` tuning constant; prototypes for queue-pair toggling, XSK pool setup, zero-copy Rx allocation/cleaning, XDP Tx cleaning, wakeup, and Rx buffer ring reallocation.
- Dependencies/config: only includes `<linux/types.h>` and forward-declares ring/VSI/netdev/XSK types, keeping callers decoupled from AF_XDP internals.
- Integration role: exposes the AF_XDP hooks consumed by the broader `i40e` Rx/Tx and netdev paths.
- Risks: `PKTS_PER_BATCH` is explicitly empirical and tied to unrolled code generation, so performance-sensitive changes here should be benchmarked rather than reasoned about abstractly.
- Study notes: use this as the map of which AF_XDP operations the rest of the driver can invoke.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/Makefile`
- Purpose: build manifest for the Intel Adaptive VF driver.
- Important symbols/config: `obj-$(CONFIG_IAVF) += iavf.o`; `iavf-y` lists the core object set (`main`, `ethtool`, `virtchnl`, `fdir`, `adv_rss`, `txrx`, `common`, `adminq`); `iavf-$(CONFIG_PTP_1588_CLOCK)` conditionally adds `iavf_ptp.o`.
- Dependencies/config: injects `-I$(src)` into both `ccflags-y` and `subdir-ccflags-y`, so in-tree headers are expected to be locally resolvable.
- Integration role: tells Kbuild how the VF driver is assembled and which features are conditionally compiled.
- Risks: object ordering matters for symbol resolution only indirectly, but missing/conditional objects can silently drop feature support such as PTP.
- Study notes: use this file to scope the VF-side code surface; it confirms that `adv_rss`, `virtchnl`, and `adminq` are first-class subsystems.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf.h`
- Purpose: main internal VF-driver header, defining adapter/VSI/vector state, queue sizing constants, AQ work flags, capability macros, filter/channel bookkeeping, and most cross-file prototypes.
- Important symbols: `struct iavf_adapter` is the central runtime object; `enum iavf_state_t` models the init/reset state machine; `aq_required` flag bits encode pending PF requests; macros like `RSS_PF`, `VLAN_ALLOWED`, `ADV_LINK_SUPPORT`, `QOS_ALLOWED` derive behavior from PF-advertised `virtchnl_vf_resource`.
- Dependencies/config: includes kernel net/TC headers, `virtchnl`, `iavf_type.h`, `iavf_txrx.h`, `iavf_fdir.h`, `iavf_adv_rss.h`, and bitmap helpers; constants such as descriptor limits and hash/LUT sizes are ABI-relevant to PF/VF messages and queue setup.
- Integration role: ties together netdev, AQ messaging, workqueue-driven state transitions, queues/vectors, MAC/VLAN filter state, advanced RSS, ADq/cloud filters, and feature negotiation.
- Risks: `struct iavf_adapter` mixes control-plane state, fast-path ring ownership, and pending-AQ bitfields, so ordering/race assumptions are easy to encode accidentally; many capability macros assume `vf_res` is valid.
- Study notes: understand this header before reading implementation files; it explains how the VF turns PF messages into driver-local feature gates and deferred work items.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq.c`
- Purpose: low-level Admin Queue implementation for the VF, covering ASQ/ARQ ring allocation, DMA buffer provisioning, register setup, command submission, completion polling, and event dequeueing.
- Important symbols: `iavf_init_adminq()` / `iavf_shutdown_adminq()` manage AQ lifetime; `iavf_asq_send_command()` is the core send path; `iavf_clean_asq()` reclaims sent descriptors and runs callbacks; `iavf_clean_arq_element()` consumes PF events/messages.
- Dependencies/config: relies on `iavf_allocate_dma_mem`, `iavf_allocate_virt_mem`, register macros such as `IAVF_VF_ATQ*`/`ARQ*`, `struct libie_aq_desc`, and the AQ metadata types from `iavf_adminq.h`.
- Integration role: this is the transport layer beneath virtchnl and all other PF communication; every VF request and asynchronous PF notification rides these queues.
- Risks: manual descriptor-ring management, DMA buffer reuse, async/postpone semantics, and timeout/error translation are the critical correctness areas; AQ init/shutdown must leave hardware registers and software counts consistent.
- Study notes: trace `iavf_asq_send_command()` in detail; it shows how the VF maps a logical command into descriptor flags, optional indirect buffers, tail bump, timeout handling, and status extraction.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq.h`
- Purpose: Admin Queue type definitions and lightweight helpers for the VF driver.
- Important symbols: `struct iavf_adminq_ring`, `struct iavf_asq_cmd_details`, `struct iavf_arq_event_info`, and `struct iavf_adminq_info`; `IAVF_ADMINQ_DESC()` / `IAVF_ADMINQ_DETAILS()` index raw descriptor and command-detail arrays.
- Dependencies/config: includes OS-dep, status, and AQ command headers; `iavf_aq_rc_to_posix()` translates firmware AQ return codes into kernel errno values, with explicit special handling for AQ timeout.
- Integration role: provides the in-memory layout shared by AQ init, send, and receive code, and the error-mapping helper likely used by higher-level control paths.
- Risks: ring metadata and descriptor-memory casting macros assume the ring buffers were allocated and typed exactly as expected; the AQ errno translation table must stay aligned with firmware error numbering.
- Study notes: pair this with `iavf_adminq.c`; the header is the structural view, while the `.c` file provides lifecycle and synchronization semantics.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq_cmd.h`
- Purpose: shared Admin Queue opcode and command-structure definitions for the VF.
- Important symbols/config: firmware API version constants, the very large `enum iavf_admin_queue_opc`, compile-time structure-length check macros, `struct iavf_aqc_vsi_properties_data`, RSS key/LUT command structs, and the PF/VF message descriptor format.
- Dependencies/config: includes `linux/net/intel/libie/adminq.h`; most structs are direct overlays of the 16-byte AQ descriptor payload, so the size-check macros are ABI enforcement.
- Integration role: forms the binary contract used by AQ commands and some hardware/VSI property programming; fields like queue mappings, security flags, VLAN flags, and RSS commands are consumed across multiple layers.
- Risks: this file is ABI-sensitive; bit masks, shifts, and struct lengths must match firmware exactly, and even “small” edits can corrupt AQ traffic or silently misprogram hardware.
- Study notes: concentrate on the commands actually referenced in visible code: queue shutdown, PF/VF messaging, RSS key/LUT access, and VSI property/security definitions.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adv_rss.c`
- Purpose: helper logic for advanced RSS configuration messages sent over virtchnl.
- Important symbols: `iavf_fill_adv_rss_cfg_msg()` builds `virtchnl_rss_cfg` protocol-header sequences; `iavf_fill_adv_rss_*_hdr()` encode per-protocol field selections; `iavf_fill_adv_rss_gtp_hdr()` handles GTP variants; `iavf_find_adv_rss_cfg_by_hdrs()` and `iavf_print_adv_rss_cfg()` manage/report cached configs.
- Dependencies/config: depends on `virtchnl_proto_hdr` macros and the bit definitions from `iavf_adv_rss.h`; uses `dev_info` for human-readable logging of configured hash fields.
- Integration role: bridges ethtool/user-requested advanced RSS policy into the serialized virtchnl configuration format the PF understands.
- Risks: only certain header combinations are supported; GTP handling mutates the protocol-header count and appends implied IPv4 headers for some modes, so off-by-one/header-order mistakes would be easy if extended.
- Study notes: treat this as a serializer from local bitmasks to virtchnl protocol-header arrays; the key concept is that `packet_hdrs` chooses protocol layers while `hash_flds` chooses which fields within those layers participate in hashing.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adv_rss.h`
- Purpose: advanced RSS state and bitmask definitions for the VF driver.
- Important symbols: `enum iavf_adv_rss_state_t`, packet-header bit definitions (`IPV4`, `IPV6`, `TCP`, `UDP`, `SCTP`, GTP variants), hash-field bit positions, and `struct iavf_adv_rss` which stores requested state plus the prebuilt `virtchnl_rss_cfg`.
- Dependencies/config: designed so hash-field enums fit in 64 bits; declares helpers implemented in `iavf_adv_rss.c`.
- Integration role: provides the VF’s internal representation of advanced RSS rules before they are pushed to the PF via virtchnl.
- Risks: packet-header and hash-field masks are an API surface between ethtool-facing logic and the virtchnl serializer; adding new fields must preserve the 64-bit budget and consistent mask semantics.
- Study notes: this header is the Rosetta stone for reading the serializer in `iavf_adv_rss.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_alloc.h`
- Purpose: declaration of memory-allocation helpers and allocation-type tags for the VF driver.
- Important symbols: `enum iavf_memory_type` distinguishes AQ buffers/rings and backing-page categories; prototypes declare DMA and virtual memory allocation/free routines.
- Dependencies/config: forward-declares `struct iavf_hw`; actual implementations are elsewhere.
- Integration role: used by AQ setup and likely ring/resource allocation code to request appropriately typed memory from the OS abstraction layer.
- Risks: allocation “type” values may feed statistics, debugging, or platform-specific allocation policy, so reusing or reordering them carelessly could have non-local effects.
- Study notes: small file, but important for understanding the AQ allocator calls in `iavf_adminq.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_common.c`
- Purpose: mixed common helpers for status/debug strings, AQ debug dumping, queue-shutdown AQ command construction, RSS key/LUT AQ wrappers, PF message sending, and VF hardware-config parsing from PF resources.
- Important symbols: `iavf_stat_str()`, `iavf_debug_aq()`, `iavf_check_asq_alive()`, `iavf_aq_queue_shutdown()`, `iavf_aq_set_rss_lut()`, `iavf_aq_set_rss_key()`, `iavf_aq_send_msg_to_pf()`, and `iavf_vf_parse_hw_config()`.
- Dependencies/config: uses `virtchnl_vf_resource`, `bitfield.h` `FIELD_PREP`, AQ command structs/opcodes, and hardware register checks; `iavf_aq_send_msg_to_pf()` defaults to async virtchnl sends unless caller overrides details.
- Integration role: sits above raw AQ transport but below higher-level VF state machines; especially important for PF messaging and translating PF-provided resources into `iavf_hw` capability fields and permanent MAC address.
- Risks: AQ debug paths expose raw descriptor/buffer contents, so they are valuable for diagnosis but tightly coupled to descriptor layout; `iavf_vf_parse_hw_config()` assumes VSI 0..N resource payloads are trustworthy and scans them for SR-IOV VSI defaults.
- Study notes: this file is a good bridge between the generic AQ layer and higher-level virtchnl logic; read it after `iavf_adminq.c` to see how real commands are packaged.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_devids.h`
- Purpose: PCI device ID definitions for the VF driver.
- Important symbols: `IAVF_DEV_ID_VF`, `IAVF_DEV_ID_VF_HV`, `IAVF_DEV_ID_ADAPTIVE_VF`, `IAVF_DEV_ID_X722_VF`.
- Dependencies/config: none beyond standard inclusion; these IDs are typically consumed by PCI ID tables elsewhere.
- Integration role: minimal but ABI-relevant hardware binding layer, determining which virtual-function devices the driver can match.
- Risks: any change here directly affects probe/bind behavior.
- Study notes: small file; keep it in mind when mapping feature differences across virtual hardware generations.
