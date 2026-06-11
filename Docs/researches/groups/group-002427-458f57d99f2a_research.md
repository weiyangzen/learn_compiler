## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_main.c`
VF-facing Thunder NIC driver entrypoint. It owns PCI probe/remove, netdev lifecycle, PF mailbox protocol, interrupt/NAPI setup, queue-count shaping, XDP/PTP/feature toggles, and high-level RX/TX completion handling.

Important symbols/configuration: `MAX_XDP_MTU` hard-gates XDP to single-buffer packets; `nicvf_send_msg_to_pf()` serializes mailbox traffic with `rx_mode_mtx`; `nicvf_handle_mbx_intr()` is the PF->VF state machine; `nicvf_open()/nicvf_stop()` orchestrate queue bring-up/teardown; `nicvf_xdp_setup()` rebuilds queue topology when a BPF program is attached; `nicvf_netdev_ops` exposes MTU/MAC/XDP/hwtstamp/rx-mode hooks.

Dependencies/integration: heavily depends on `nicvf_queues.*` for queue allocation/config and on `thunder_bgx.*` plus `cavium_ptp` for link stats/state and timestamp conversion. The file is the glue between Linux netdev/NAPI/XDP APIs and Thunder hardware plus PF-managed resources.

Risks: mailbox ACK/NACK is polled with sleeps and timeout, so PF responsiveness is a hard dependency; multi-Qset mode passes raw `struct nicvf *` values through mailbox messages, which is a strong trust assumption; XDP only works for contiguous single-buffer RX and forces MTU limits; init/cleanup paths are long and recursive because primary VFs can open/stop secondary qsets.

Study notes: trace the control flow `probe -> register_misc_interrupt -> READY mailbox -> open -> request_sqs -> register_interrupts -> init_resources`; for datapath reading, pair `nicvf_cq_intr_handler()` with `nicvf_rcv_pkt_handler()` and `nicvf_snd_pkt_handler()`.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_queues.c`
Low-level queue and buffer implementation for Thunder NIC VFs. It allocates descriptor rings, manages RBDR page recycling, builds SQ descriptors for normal TX/XDP/TSO, converts CQEs into SKBs, and programs per-queue hardware state.

Important symbols/configuration: `nicvf_alloc_q_desc_mem()`/`nicvf_free_q_desc_mem()` manage DMA-coherent rings; `nicvf_init_rbdr()` and `nicvf_refill_rbdr()` drive RX buffer supply; `nicvf_init_snd_queue()` marks early SQs as XDP TX queues when needed; `nicvf_sq_append_skb()` and `nicvf_xdp_sq_append_pkt()` build TX work; `nicvf_config_data_transfer()` is the full enable/disable sequence for RQ/CQ/SQ/RBDR.

Dependencies/integration: consumes descriptor/register definitions from `q_struct.h`, `nicvf_queues.h`, and `nic_reg.h`; calls back into mailbox helpers in `nicvf_main.c`; plugs into netdev XDP and SKB APIs plus DMA/IOMMU helpers.

Risks: RX page recycling is refcount-sensitive, especially the XDP fast path with cached DMA addresses; software TSO path in `nicvf_sq_append_tso()` uses `virt_to_phys()` for payload gathers, so DMA/IOMMU assumptions are critical; teardown logic is subtle, and `nicvf_free_snd_queue()` visibly skips the unmap/free path for non-XDP queues unless cleanup already happened elsewhere; refill/work/tasklet split means buffer starvation recovery depends on delayed work rescheduling.

Study notes: read resource lifetime in order `nicvf_set_qset_resources() -> nicvf_alloc_resources() -> *_config(enable) -> nicvf_free_resources()`; for RX understand `RBDR desc -> CQE rb_ptrs -> nicvf_iova_to_phys() -> build_skb()/skb_add_rx_frag()`.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_queues.h`
Shared queue constants, queue-state structures, register/descriptor helpers, and exported queue API for the Thunder VF driver.

Important symbols/configuration: per-qset maxima (`MAX_*_QUEUES_PER_QS`), interrupt vector layout (`NICVF_INTR_ID_*`), queue lengths/thresholds (`SND_QUEUE_LEN`, `CMP_QUEUE_LEN`, `RCV_BUF_COUNT`, `CMP_QUEUE_PIPELINE_RSVD`), hardware error enums, and core structs `rbdr`, `rcv_queue`, `cmp_queue`, `snd_queue`, `queue_set`. `nicvf_iova_to_phys()` centralizes IOMMU-aware address translation.

Dependencies/integration: includes `net/xdp.h` and `q_struct.h`, so it bridges Linux XDP state with hardware descriptor formats. The declarations here are consumed by both `nicvf_main.c` and `nicvf_queues.c`.

Risks: many limits are encoded as compile-time constants, so queue-count logic elsewhere assumes these exact capacities; structure layout and cacheline annotations matter for performance and for code that casts descriptor memory.

Study notes: this header is the map for the whole VF datapath. Read it before the `.c` files to understand queue counts, ring sizes, interrupt numbering, and which stats/errors the implementation tracks.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/q_struct.h`
Hardware ABI header for Thunder queue descriptors, CQEs, SQ subdescriptors, and queue config register bitfields.

Important symbols/configuration: descriptor enums such as `cqe_type`, `sq_subdesc_type`, `cpi_algorithm_type`, `rss_algorithm_type`; wire-format structs `cqe_rx_t`, `cqe_send_t`, `sq_hdr_subdesc`, `sq_gather_subdesc`, `rbdr_entry_t`; queue config bitfield structs `rq_cfg`, `cq_cfg`, `sq_cfg`, `rbdr_cfg`, `qs_cfg`.

Dependencies/integration: this file is consumed directly by queue code and indirectly by the VF driver. It is effectively the software definition of what the NIC DMA engine and queue registers expect.

Risks: all structs are endian-conditional bitfields, so correctness depends on exact compiler/kernel bitfield conventions; any change here is ABI-breaking for hardware interaction; mixed semantic duplicates exist (`CQ_RX_ERROP_*` and `CQE_RX_ERR_*`) and require careful use.

Study notes: treat this as protocol documentation. When reading queue code, keep this open to decode fields like `subdesc_cnt`, `tso_start`, `rb*_ptr`, and `send_status`.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_bgx.c`
Physical BGX/RGX MAC/LMAC driver. It discovers MAC blocks, reads firmware-provided lane/mode configuration, initializes SGMII/XAUI/XFI/RGMII paths, manages multicast/DMAC filtering, polls or tracks link state, and exports services to NIC PF/VF code.

Important symbols/configuration: exported topology/state helpers `bgx_get_map()`, `bgx_get_lmac_count()`, `bgx_get_lmac_link_state()`, `bgx_get/set_lmac_mac()`; filter management via `bgx_set_dmac_cam_filter()`, `bgx_set_xcast_mode()`, `bgx_reset_xcast_mode()`; per-LMAC enable paths `bgx_lmac_sgmii_init()`, `bgx_lmac_xaui_init()`, `bgx_lmac_enable()`; ACPI/OF PHY discovery helpers.

Dependencies/integration: depends on `thunder_bgx.h` register map and public API, on Linux PHY/OF/ACPI layers, and on `thunder_xcv.c` for RGX/XCV RGMII bring-up. Other Thunder NIC components use its exported symbols for link state, MAC filters, stats, loopback, PTP RX timestamp insertion, and pause settings.

Risks: the driver trusts low-level firmware to preconfigure QLM/LMAC mode and sometimes autoneg state; global `bgx_vnic[]` is shared exported state; multicast filter accounting is per-VF via `vf_map` and must stay consistent across resets; link maintenance mixes PHY callbacks and polling workqueues depending on mode.

Study notes: separate the code mentally into four concerns: topology discovery (`bgx_get_qlm_mode()`), PHY enumeration (`bgx_init_*_phy()`), MAC init (`bgx_lmac_*_init()`), and exported service helpers used by the NIC side.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_bgx.h`
Register map and public interface for BGX/RGX MAC blocks.

Important symbols/configuration: device/subsystem IDs, BGX/LMAC sizing constants, DMAC/filter limits, register offsets/bit definitions for CMR/SPU/SMU/GMP blocks, multicast mode flags (`BGX_XCAST_*`), LMAC mode enum, exported control/stat APIs, and `struct bgx_stats`.

Dependencies/integration: included by the BGX implementation and by the NIC side that queries link/MAC state or requests loopback, pause, timestamping, and multicast filter updates.

Risks: this is a hardware contract header; wrong bit definitions or wrong LMAC mode interpretation would break all higher-level link management.

Study notes: use it as the symbolic reference when following `thunder_bgx.c` register programming, especially the split between SMU/SPU (10G-class) and GMP/PCS/GMI (SGMII/RGMII-class) paths.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_xcv.c`
Minimal PCI driver for the Thunder XCV block used with RGX/RGMII. It exposes two global helper routines to initialize the block and change link speed/state.

Important symbols/configuration: singleton `xcv`, register definitions for `XCV_RESET`, `XCV_DLL_CTL`, `XCV_CTL`, `XCV_BATCH_CRD_RET`; exported `xcv_init_hw()` and `xcv_setup_link()`; simple probe/remove around BAR mapping.

Dependencies/integration: consumed by `thunder_bgx.c` when handling RGX-based RGMII ports. It does not create a netdev; it exists as a support block driver.

Risks: global singleton design means only one active XCV context is expected; there is no locking around exported helpers; `xcv_setup_link()` hardcodes speed encoding and direct reset sequencing, so caller ordering matters.

Study notes: read this as a hardware-side helper, not as a full network driver. The important integration point is `bgx_lmac_rx_tx_enable()`/`bgx_sgmii_change_link_state()` calling into it.

## `sources/bpf-next/drivers/net/ethernet/chelsio/Kconfig`
Kconfig menu for Chelsio Ethernet drivers. It defines the vendor gate and per-generation driver options, plus related optional features.

Important symbols/configuration: `NET_VENDOR_CHELSIO` vendor menu; `CHELSIO_T1`, `CHELSIO_T3`, `CHELSIO_T4`, `CHELSIO_T4VF`; feature toggles `CHELSIO_T1_1G`, `CHELSIO_T4_DCB`, `CHELSIO_T4_FCOE`; hidden/common `CHELSIO_LIB`; inline crypto sub-Kconfig inclusion.

Dependencies/integration: selects build-time dependencies like `CRC32`, `MDIO`, `FW_LOADER`, `ZLIB_DEFLATE`; constrains T4 with `PCI`, optional TLS, and optional PTP clock support. It drives which Chelsio subdirectories the Makefiles build.

Risks: feature dependencies are strict and hardware-generation-specific; `CHELSIO_LIB` is tristate without a prompt, so it is intended as an internal dependency carrier.

Study notes: this file is the entrypoint for understanding which Chelsio codepaths are even compiled. Module names are documented here (`cxgb`, `cxgb3`, `cxgb4`, `cxgb4vf`).

## `sources/bpf-next/drivers/net/ethernet/chelsio/Makefile`
Top-level build routing for Chelsio Ethernet drivers.

Important symbols/configuration: maps config symbols to subdirectories: `cxgb/`, `cxgb3/`, `cxgb4/`, `cxgb4vf/`, `libcxgb/`, `inline_crypto/`.

Dependencies/integration: directly mirrors the Kconfig structure; the kernel build system descends only into enabled driver families.

Risks: none in logic, but it is the build graph root for the Chelsio subtree.

Study notes: useful for quickly locating which directory implements a given `CONFIG_CHELSIO_*` option.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/Makefile`
Build recipe for the Chelsio T1 `cxgb` driver.

Important symbols/configuration: always builds `cxgb.o` when `CONFIG_CHELSIO_T1=y/m`; optional 1G support adds `mv88e1xxx.o` and `vsc7326.o` via `cxgb-$(CONFIG_CHELSIO_T1_1G)`; base object list is `cxgb2.o espi.o tp.o pm3393.o sge.o subr.o mv88x201x.o my3126.o`.

Dependencies/integration: ties the T1/T2 core to PHY/MAC support objects and the optional 1G pieces exposed in Kconfig.

Risks: object composition changes with `CHELSIO_T1_1G`, so any code research on runtime behavior should check whether those PHY support files are actually compiled in.

Study notes: this is the quickest inventory of the T1 driver’s major implementation units.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/common.h`
Core shared header for the legacy Chelsio T1/T2 driver family. It defines driver identity, board/chip enums, adapter/port/parameter structures, and many subsystem entry points.

Important symbols/configuration: `adapter`, `adapter_params`, `port_info`, `board_info`, `link_config`, `sge_params`, `tp_params`, `mc5_params`; capability macros like `SUPPORTED_PAUSE`, `SUPPORTED_LOOPBACK`; chip helpers `t1_is_T1B()`, `is_T2()`, `vlan_tso_capable()`; many externs for TPI, interrupt, board, EEPROM, and link-management routines.

Dependencies/integration: includes PCI/netdev/ethtool/MDIO/CRC32 primitives and is the common type foundation for the T1 driver’s MAC/PHY/SGE/TP code. `cphy.h` builds directly on these types.

Risks: this is older-style driver infrastructure with many global-ish conventions, bitmask capabilities, and direct MMIO assumptions; structure layout is central across the subtree, so accidental changes would ripple widely.

Study notes: start here when learning `cxgb`: it names the major hardware blocks (`sge`, `espi`, `tp`), the board taxonomy, and the per-port linkage between netdev, MAC, and PHY objects.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cphy.h`
PHY abstraction layer for the Chelsio T1 driver. It wraps MDIO access and defines the operation tables for per-PHY implementations.

Important symbols/configuration: `struct mdio_ops`, `struct cphy_ops`, `struct cphy`, `struct gphy`; convenience wrappers `cphy_mdio_read()`, `cphy_mdio_write()`, `simple_mdio_read()`, `simple_mdio_write()`, and `cphy_init()`; exported PHY factories `t1_my3126_ops`, `t1_mv88e1xxx_ops`, `t1_vsc8244_ops`, `t1_mv88x201x_ops`.

Dependencies/integration: depends on `common.h` for `adapter_t`, `board_info`, and netdev context. Concrete PHY drivers plug into these ops tables, and MAC/link code in the driver uses the abstract `cphy` API.

Risks: `cphy_init()` only partially initializes MDIO fields when `mdio_ops` is present, so callers must supply coherent ops/state; asynchronous PHY work is embedded in `struct cphy`, making lifecycle ordering important.

Study notes: this header shows the intended separation of concerns: board-specific MDIO transport, per-PHY behavior, and generic driver-side link control.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cpl5_cmd.h`
Protocol/ABI header for Chelsio CPL5 commands and replies. It defines the command opcodes, error codes, helper macros, and binary layouts for control/data messages exchanged with the adapter.

Important symbols/configuration: `enum CPL_opcode`, `enum CPL_error`, `MK_OPCODE_TID()`, `GET_TID()`, `union opcode_tid`; large family of request/reply structs such as `cpl_pass_open_req`, `cpl_act_open_req`, `cpl_rx_data`, `cpl_tx_pkt`, `cpl_tx_pkt_lso`, `cpl_l2t_*`, `cpl_rte_*`, `cpl_smt_*`.

Dependencies/integration: uses endian guards from `<asm/byteorder.h>` and is consumed by the Chelsio transport/offload code to encode/decode firmware or adapter messages. It is an ABI definition, not ordinary internal structs.

Risks: extremely layout-sensitive; endian-conditioned bitfields and network byte order fields must match hardware/firmware exactly. The comment on `struct cpl_tx_pkt` explicitly calls out alignment constraints, which is a sign that packing assumptions are part of the interface.

Study notes: read this like a wire-format spec. The opcode/TID helpers and the TX/RX packet command structs are the best anchors before studying the actual `cxgb` transport code.
