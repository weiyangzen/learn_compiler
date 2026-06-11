## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ixgbevf_main.c`
Purpose: the main Intel `ixgbevf` VF netdev driver implementation. It owns PCI probe/remove, netdev lifecycle, MSI-X/NAPI setup, Tx/Rx datapaths, XDP fast path, reset/watchdog work, queue/ring allocation, and stats.

Important symbols/configuration: `ixgbevf_pci_tbl`, `ixgbevf_probe/remove`, `ixgbevf_open/close`, `ixgbevf_up/down/reinit_locked/reset`, `ixgbevf_clean_rx_irq`, `ixgbevf_clean_tx_irq`, `ixgbevf_xmit_frame_ring`, `ixgbevf_xdp_setup`, `ixgbevf_service_task`, queue/vector allocators, dynamic ITR (`ixgbevf_set_itr`). Module param `debug`; PF/VF capability negotiation feeds MTU, RSS, IPsec, ESX mailbox, queue counts.

Dependencies: Linux PCI/netdev/NAPI/DMA/XDP/BPF APIs; register access and mailbox/mac-op abstractions from `vf.h`/`vf.c` and `mbx.*`; device register macros from `regs.h`; external helpers such as IPsec and ethtool ops from other driver files not shown.

Integration role: top-level orchestration layer between Linux networking and VF hardware/PF mailbox policy. `hw->mac.ops.*` hides PF/Hyper-V differences, while this file drives queue state, interrupts, and packet handling.

Risks: heavy concurrency and state-bit coupling (`__IXGBEVF_*`), many ordering barriers around descriptors and queue wakeups, DMA map/unmap correctness, partial-frame/XDP/legacy-Rx branching, and fatal dependence on MSI-X availability. Reconfiguration paths (`XDP`, queue reset, MTU change, suspend/resume, PCI error recovery) are particularly sensitive.

Study notes: read as four flows: `probe -> sw_init -> interrupt scheme -> register_netdev`; `open -> setup resources -> configure -> request_irq -> up_complete`; NAPI poll with Rx page reuse/build_skb/XDP; service workqueue for reset/watchdog/hang detection.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/mbx.c`
Purpose: VF mailbox transport implementation for PF/VF communication, including polling, lock ownership, request/ack exchange, and legacy vs newer mailbox behavior.

Important symbols/configuration: `ixgbevf_poll_mbx`, `ixgbevf_write_mbx`, `ixgbevf_poll_for_msg/ack`, `ixgbevf_obtain_mbx_lock_vf`, `ixgbevf_read_mbx_vf`, `ixgbevf_write_mbx_vf`, and exported ops tables `ixgbevf_mbx_ops` / `ixgbevf_mbx_ops_legacy`. Timeout/delay come from `hw->mbx.timeout` and `hw->mbx.udelay`.

Dependencies: register access helpers from `vf.h`; mailbox bit definitions from `mbx.h`; Linux delay helpers. Used indirectly by higher-level MAC operations in `vf.c`.

Integration role: low-level synchronization layer under all PF-mediated VF operations such as reset, MAC/VLAN programming, queue queries, feature/API negotiation, and link-state queries.

Risks: busy-wait polling with udelays, subtle read-to-clear semantics cached through `hw->mbx.vf_mailbox`, and behavior differences between legacy and current mailbox protocols. Lock release responsibility is embedded in write paths and easy to misuse if ops are mixed incorrectly.

Study notes: compare modern `write/read` flow with legacy variants; the main distinction is how lock release and ACK handling are encoded in `VFMAILBOX`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/mbx.h`
Purpose: mailbox register layout, protocol constants, API-version enum, and PF/VF message opcode definitions.

Important symbols/configuration: `IXGBE_VFMAILBOX_*` bits, `IXGBE_VF_RESET`, `IXGBE_VF_SET_MAC_ADDR`, `IXGBE_VF_GET_QUEUE`, `IXGBE_VF_GET_RETA`, `IXGBE_VF_FEATURES_NEGOTIATE`, `enum ixgbe_pfvf_api_rev`, and init timing constants `IXGBE_VF_MBX_INIT_TIMEOUT/DELAY`.

Dependencies: includes `vf.h`; consumed by `mbx.c` and `vf.c`.

Integration role: shared ABI contract between VF driver code and PF mailbox protocol. This header is the key to interpreting message words and capability versioning.

Risks: protocol constants are effectively firmware/driver ABI. Wrong version/opcode assumptions would break PF negotiation or silently mis-handle responses. There is also a typo in the comment for `IXGBE_VT_MSGINFO_MASK` (“exra”), but not functional.

Study notes: track version-gated features from here into `vf.c` call sites; many runtime branches are keyed directly off this enum.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/regs.h`
Purpose: VF-visible register offsets and a small set of VFMRQC/flush constants.

Important symbols/configuration: queue register blocks (`VFRDBAL/H`, `VFRDLEN`, `VFRXDCTL`, `VFTDBAL/H`, `VFTDLEN`, `VFTXDCTL`), interrupt registers (`VTEICR/S/M/C`, `VTEITR`, `VTIVAR`), stats registers, RSS registers (`VFRSSRK`, `VFRETA`, `VFMRQC`), and `IXGBE_WRITE_FLUSH`.

Dependencies: consumed by `vf.c`, `mbx.c`, and `ixgbevf_main.c`.

Integration role: hardware register ABI layer for the VF side. All descriptor-ring setup, interrupt moderation, link/stat reads, and RSS programming depend on these offsets.

Risks: pure register-definition header, so correctness is entirely ABI-sensitive. A wrong offset or bit constant would corrupt queue programming or stats.

Study notes: pair this header with queue configuration functions in `ixgbevf_main.c` to understand the hardware programming sequence.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/vf.c`
Purpose: hardware-facing VF MAC operation implementations, mostly mediated through the mailbox. Handles reset/init/start/stop, MAC/VLAN/multicast programming, API/feature negotiation, link checks, queue queries, and Hyper-V variants.

Important symbols/configuration: `ixgbevf_mac_ops` / `ixgbevf_hv_mac_ops`, `ixgbevf_reset_hw_vf`, `ixgbevf_check_mac_link_vf`, `ixgbevf_set_rar_vf`, `ixgbevf_set_vfta_vf`, `ixgbevf_set_rlpml_vf`, `ixgbevf_update_xcast_mode`, `ixgbevf_negotiate_api_version_vf`, `ixgbevf_negotiate_features_vf`, `ixgbevf_get_queues`, and per-device `ixgbevf_*_info` tables.

Dependencies: `vf.h`, `ixgbevf.h`, mailbox helpers, register macros. Exposed to `ixgbevf_main.c` via `hw->mac.ops`.

Integration role: middle layer translating generic driver intent into PF mailbox messages or Hyper-V config-space behavior. This file is where MAC-type and API-version capability differences are encoded.

Risks: many behaviors are version-gated and can legitimately return `-EOPNOTSUPP`; callers must tolerate that. Link-state logic is subtle because it combines mailbox reset detection, direct `VFLINKS` reads, and CTS mailbox status. Hyper-V implementations are intentionally partial/stubbed for several ops.

Study notes: start from `ixgbevf_reset_hw_vf` and `ixgbevf_negotiate_api_version_vf`; then map each `hw->mac.ops` callback to the driver call sites in `ixgbevf_main.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/vf.h`
Purpose: core VF hardware abstraction types and register-access helpers shared by `ixgbevf`.

Important symbols/configuration: `struct ixgbe_mac_operations`, `struct ixgbe_mbx_operations`, `struct ixgbe_hw`, `struct ixgbe_mac_info`, `struct ixgbe_mbx_info`, `struct ixgbevf_hw_stats`, `struct ixgbevf_info`, and `IXGBE_READ_REG` / `IXGBE_WRITE_REG` wrappers with removed-device protection.

Dependencies: includes PCI/netdevice headers plus `defines.h`, `regs.h`, `mbx.h`.

Integration role: central contract between the high-level driver (`ixgbevf_main.c`) and hardware/mailbox implementations (`vf.c`, `mbx.c`). It also defines the minimal hardware model stored in `adapter->hw`.

Risks: very ABI-heavy. Removed-device detection is just `!(hw_addr)`, so callers rely on disciplined `hw_addr = NULL` teardown. Function-pointer tables make behavior easy to swap, but also easy to mismatch if initialization is incomplete.

Study notes: treat this as the map for the whole VF subdriver; almost every meaningful cross-file dependency is declared here.

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/Kconfig`
Purpose: Kconfig entries for Intel’s common Ethernet library modules.

Important symbols/configuration: `CONFIG_LIBETH` builds shared Rx/Tx routines and selects `PAGE_POOL`; `CONFIG_LIBETH_XDP` builds XDP/XSk helpers and selects `LIBETH`.

Dependencies: kernel Kconfig system; `LIBETH_XDP` depends on `LIBETH` by selection.

Integration role: enables reusable infrastructure for multiple Intel drivers instead of per-driver copies of page-pool/XDP support.

Risks: library is build-gated only; no runtime policy here. `if COMPILE_TEST` means visibility differs outside test builds.

Study notes: combine with the `Makefile` to see module boundaries: base library vs XDP extension.

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/Makefile`
Purpose: build composition for `libeth` and `libeth_xdp`.

Important symbols/configuration: `libeth-y := rx.o tx.o`; `libeth_xdp-y := xdp.o xsk.o`; module objects keyed by `CONFIG_LIBETH` and `CONFIG_LIBETH_XDP`.

Dependencies: Kbuild.

Integration role: shows the layering clearly: base Rx/Tx primitives are always in `libeth`, while XDP/XSk code is split into a second module.

Risks: module split matters because `tx.c` uses static calls that are attached/detached by `libeth_xdp`.

Study notes: use this to understand why `tx.c` has null static calls and why `xdp.c` performs module init/exit attachment.

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/priv.h`
Purpose: private internal interface between `libeth` base code and optional `libeth_xdp` helpers.

Important symbols/configuration: `struct libeth_xdp_ops`, `libeth_attach_xdp`, `libeth_detach_xdp`, `libeth_xsk_tx_return_bulk`, `libeth_xsk_prog_exception`, and exported slow-path XSk metadata ops `libeth_xsktmo_slow`.

Dependencies: Linux types plus forward declarations for XDP/XSk-related types.

Integration role: lets `libeth` base code install XDP-specific callbacks at runtime without a hard link-time dependency.

Risks: callback registration is global process-wide state via static-call targets. Ordering between module load/unload and users of those calls matters.

Study notes: this header explains the design in `tx.c`: base module stays usable even when `libeth_xdp` is absent.

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/rx.c`
Purpose: shared Rx buffer/page-pool sizing and packet-type helper logic for Intel Ethernet drivers.

Important symbols/configuration: page-pool sizing helpers `libeth_rx_hw_len_mtu`, `libeth_rx_hw_len_truesize`, `libeth_rx_page_pool_params`, zero-copy variant `libeth_rx_page_pool_params_zc`, queue lifecycle `libeth_rx_fq_create/destroy`, slow recycle `libeth_rx_recycle_slow`, and `libeth_rx_pt_gen_hash_type`.

Dependencies: `page_pool`, XDP page-pool registration, `net/libeth/rx.h`, export infrastructure.

Integration role: reusable queue setup and buffer-dimension logic for drivers using libeth. It centralizes headroom/truesize/HW length policy and one piece of packet-type-to-XDP hash mapping.

Risks: sizing math is subtle and directly affects DMA-sync lengths, page fragmentation, and zerocopy eligibility. `libeth_rx_page_pool_params_zc` only supports certain queue types.

Study notes: the most valuable part is the distinction between hardware writeable length vs buffer truesize; that determines memory efficiency and XDP/zerocopy behavior.

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/tx.c`
Purpose: shared Tx completion glue, especially for drivers that may complete both regular and XDP SQEs.

Important symbols/configuration: null static calls `bulk` and `xsk`, `libeth_tx_complete_any`, and `libeth_attach_xdp`.

Dependencies: `net/libeth/xdp.h`, `priv.h`, static-call infrastructure.

Integration role: allows the base Tx completion path to stay generic while optionally delegating XDP buffer return logic to `libeth_xdp`.

Risks: behavior for XDP SQEs depends on whether `libeth_xdp` has registered callbacks. Without that module, XDP cleanup is intentionally not handled here.

Study notes: small file, but architecturally important because it decouples base `libeth` from optional XDP implementation.

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/xdp.c`
Purpose: common XDP infrastructure on top of `libeth`: XDPSQ sharing/locking, clean-up timers, XDP_TX bulk return/error handling, stash save/restore for partial Rx frames, queue thresholds, and advertised netdev XDP features.

Important symbols/configuration: `libeth_xdpsq_share` static key; lock/timer helpers; `libeth_xdp_tx_exception`; `libeth_xdp_xmit_return_bulk`; `libeth_xdp_load_stash/save_stash`; `libeth_xdp_prog_exception`; `libeth_xdp_return_buff_bulk`; `libeth_xdp_queue_threshold`; `__libeth_xdp_set_features`; module init registering `xdp_ops`.

Dependencies: `net/libeth/xdp.h`, `priv.h`, XDP tracepoints, static keys, delayed work, XSk helper callbacks.

Integration role: optional XDP companion module that plugs buffer-freeing callbacks into `libeth`, provides slow paths and feature-advertising helpers, and supports both driver-owned XDP buffers and `.ndo_xdp_xmit` flows.

Risks: global static-call/static-key state means load/unload ordering matters. Exception paths are correctness-critical because they decide whether bulk state is retried, dropped, or returned to XSk/core. Stash helpers support partial-frame continuation and are easy to misuse.

Study notes: focus on the split between hot-path inline helpers assumed elsewhere and the cold exported helpers here; this file mostly implements the out-of-line slow/control paths.

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/xsk.c`
Purpose: AF_XDP/XSk-specific helpers layered on `libeth_xdp`.

Important symbols/configuration: `libeth_xsk_tx_return_bulk`, `libeth_xsktmo_slow`, `libeth_xsk_buff_free_slow`, `libeth_xsk_buff_add_frag`, `__libeth_xsk_run_prog_slow`, `libeth_xsk_prog_exception`, `libeth_xskfq_create/destroy`, `libeth_xsk_init_wakeup`, `libeth_xsk_wakeup`, `libeth_xsk_setup_pool`.

Dependencies: `net/libeth/xsk.h`, `priv.h`, XSk pool APIs, NAPI scheduling/IPI helpers.

Integration role: provides slow-path buffer management, queue refill metadata, wakeup mechanics, and pool DMA mapping for AF_XDP-enabled Intel drivers.

Risks: wakeup scheduling crosses CPUs and relies on correct queue-to-CPU mapping; pool setup must pair map/unmap with the right DMA attrs; XSk exception handling can return `LIBETH_XDP_ABORTED` on ENOBUFS/wakeup configurations, which affects poll control flow.

Study notes: good file to study if tracing how generic XDP support extends to AF_XDP zero-copy queues.

## `sources/bpf-next/drivers/net/ethernet/intel/libie/Kconfig`
Purpose: Kconfig for Intel-specific library layers on top of `libeth`.

Important symbols/configuration: `CONFIG_LIBIE` selects `LIBETH`; `CONFIG_LIBIE_ADMINQ` enables admin-queue helpers; `CONFIG_LIBIE_FWLOG` selects `LIBIE_ADMINQ` and enables firmware logging support.

Dependencies: Kconfig and `LIBETH`.

Integration role: defines three layers: generic Intel Ethernet helpers, adminq ABI helpers, and firmware logging support.

Risks: none in code terms; feature availability depends on configuration granularity.

Study notes: the layering mirrors the `Makefile`: `libie` base, then adminq, then fwlog.

## `sources/bpf-next/drivers/net/ethernet/intel/libie/Makefile`
Purpose: build composition for `libie`, `libie_adminq`, and `libie_fwlog`.

Important symbols/configuration: `libie-y := rx.o`, `libie_adminq-y := adminq.o`, `libie_fwlog-y := fwlog.o`.

Dependencies: Kbuild.

Integration role: shows that `libie` base is currently tiny, with admin queue and firmware logging separated into optional modules.

Risks: module boundary matters for symbol namespaces and dependency order.

Study notes: use with the Kconfig to understand which functionality is always present versus optional.

## `sources/bpf-next/drivers/net/ethernet/intel/libie/adminq.c`
Purpose: stringification helper for Intel admin-queue error codes.

Important symbols/configuration: `libie_aq_str_arr`, `libie_aq_str`, and namespace export `LIBIE_ADMINQ`.

Dependencies: `linux/net/intel/libie/adminq.h` for enum values; module/export infrastructure.

Integration role: shared debug/diagnostic helper for drivers or libraries using Intel adminq return codes.

Risks: only correctness risk is enum/table drift; unknown values fall back to `"LIBIE_AQ_RC_UNKNOWN"`.

Study notes: straightforward utility file; mainly useful when reading firmware/adminq error handling elsewhere.

## `sources/bpf-next/drivers/net/ethernet/intel/libie/fwlog.c`
Purpose: shared firmware logging support using Intel admin queue commands plus a debugfs control/data interface and an in-memory ring of fixed-size log buffers.

Important symbols/configuration: ring helpers (`libie_fwlog_alloc_ring_buffs`, `libie_fwlog_realloc_rings`, `libie_fwlog_ring_full/empty`), AQ commands (`libie_aq_fwlog_set/get/register`), lifecycle (`libie_fwlog_init/deinit`, `libie_fwlog_reregister`), data ingestion (`libie_get_fwlog_data`), and multiple debugfs file ops for module levels, enable, log size, data, and message count.

Dependencies: debugfs, seq_file, vmalloc, PCI/device logging, `linux/net/intel/libie/fwlog.h`, external `send_cmd` callback through `fwlog->api`.

Integration role: reusable library for Intel drivers that support FW log AQ commands. It caches firmware support, mirrors current FW config locally, exposes user controls via debugfs, and buffers async log payloads from ARQ events.

Risks: lots of user-input parsing and debugfs mutable state; ring management intentionally overwrites oldest data when full; registration and configuration ordering matters; some operations refuse changes while logging is active. Memory use can grow up to multi-megabyte log rings.

Study notes: follow three layers: AQ protocol wrappers, local ring-buffer storage, debugfs UI. The ring stores raw fixed-size blocks, not parsed log lines.

## `sources/bpf-next/drivers/net/ethernet/intel/libie/rx.c`
Purpose: lookup table mapping Intel hardware packet-type encodings to parsed `libeth_rx_pt` metadata, including XDP hash-type hints.

Important symbols/configuration: macro family `LIBIE_RX_PT*` and exported LUT `libie_rx_pt_lut[LIBIE_RX_PT_NUM]`.

Dependencies: `linux/net/intel/libie/rx.h`, symbol namespace `LIBIE`, and `LIBETH` packet-type enums/structures.

Integration role: shared O(1) parser table for Intel drivers like i40e/ice/iavf-style packet types, avoiding per-driver decode logic.

Risks: table correctness is ABI-sensitive; macro expansion is dense and nontrivial to audit. If hardware packet-type definitions change, this LUT must stay synchronized.

Study notes: best read by expanding the macro families mentally into categories: raw L2/L3, IPv4/IPv6, and tunneled variants. The file is data-centric rather than algorithmic.
