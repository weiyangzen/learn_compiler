## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ptp.c`
- Purpose: VF-side PTP support centered on indirect PHC reads over virtchnl, Rx hardware timestamp enablement, and PTP clock registration with the kernel PTP subsystem.
- Important symbols: `iavf_ptp_set_timestamp_mode()` only accepts `HWTSTAMP_TX_OFF` and maps any supported Rx request to `HWTSTAMP_FILTER_ALL`; `iavf_ptp_cap_supported()` gates all behavior on negotiated PF capabilities; `iavf_read_phc_indirect()` waits up to `HZ` for a `VIRTCHNL_OP_1588_PTP_GET_TIME` reply; `iavf_ptp_extend_32b_timestamp()` reconstructs 64-bit nanoseconds from 32-bit hardware timestamps plus cached PHC time.
- Dependencies/configuration: built around `CONFIG_PTP_1588_CLOCK`, `virtchnl` PTP opcodes/caps, `ptp_clock_kernel`, wait queues, delayed work, and `adapter->ptp` state populated elsewhere.
- Integration role: registers `ptp_clock_info`, attaches `adapter->ptp` to each Rx ring so Rx completion can extend timestamps, and queues PTP AQ commands for `iavf_virtchnl_send_ptp_cmd()` in `iavf_virtchnl.c`.
- Risks: no Tx timestamping or PHC settime support (`-EOPNOTSUPP`); indirect PHC reads are explicitly high-latency; correctness of 32->64-bit extension depends on `cached_phc_time` being refreshed within about 1 second; `extack` is accepted but unused.
- Study notes: follow the end-to-end path `iavf_ptp_init()` -> `ptp_schedule_worker()` -> `iavf_ptp_cache_phc_time()` and pair it with `VIRTCHNL_OP_1588_PTP_GET_TIME` completion handling in `iavf_virtchnl.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ptp.h`
- Purpose: public PTP interface for the iavf driver, plus no-op stubs when PTP support is compiled out.
- Important symbols: `IAVF_PTP_40B_TSTAMP_VALID` marks valid flex-descriptor timestamps; exported APIs include init/release/cap processing, virtchnl PTP command sending, timestamp config, and 32-bit timestamp extension.
- Dependencies/configuration: all real declarations are behind `IS_ENABLED(CONFIG_PTP_1588_CLOCK)`; fallback inline stubs keep callers buildable without `#ifdef` clutter.
- Integration role: consumed by Rx/Tx code and virtchnl code to share PTP helpers without direct knowledge of implementation details.
- Risks: stubbed `iavf_ptp_set_ts_config()` returns `-1` instead of a standard errno constant, and stubbed `iavf_ptp_extend_32b_timestamp()` returns `0`, so call sites must already be capability-gated.
- Study notes: this header is the compile-time contract that makes PTP optional while keeping runtime call sites simple.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_register.h`
- Purpose: register/bitfield definitions for VF admin queue, interrupt, queue tail, and RSS-related MMIO registers.
- Important symbols: `IAVF_VFINT_DYN_CTLN1(...)` and related masks drive interrupt rearming/writeback behavior in `iavf_txrx.c`; `IAVF_QRX_TAIL1` and `IAVF_QTX_TAIL1` are queue tail doorbells; ARQ/ATQ registers describe admin queue layout.
- Dependencies/configuration: relies on `IAVF_MASK()` from `iavf_type.h`; pure macro header with no code.
- Integration role: low-level ABI boundary to hardware registers used by Tx/Rx fast path and control path register programming.
- Risks: register constants are hardware-contract sensitive; misuse of shift/mask pairs or wrong index domains would corrupt interrupt/queue behavior.
- Study notes: when reading the data path, map `wr32(..., IAVF_VFINT_DYN_CTLN1(...), ...)` and `writel(..., ring->tail)` back to this file.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_status.h`
- Purpose: legacy driver-local status enum covering admin queue, firmware, resource, and parameter failures.
- Important symbols: `enum iavf_status` spans `IAVF_SUCCESS` through many negative internal error codes such as `IAVF_ERR_ADMIN_QUEUE_TIMEOUT`, `IAVF_ERR_NOT_READY`, and `IAVF_NOT_SUPPORTED`.
- Dependencies/configuration: standalone enum header, later translated to Linux errno by helper code not shown here.
- Integration role: `iavf_virtchnl.c` uses these status values for PF messaging and for logging via `iavf_stat_str()`/`iavf_status_to_errno()`.
- Risks: these are not Linux errno values even though they are negative; mixing them directly with kernel errno semantics would be easy to get wrong without conversion helpers.
- Study notes: keep separate the three status layers visible in this subset: `enum iavf_status`, Linux `-Exxx`, and `virtchnl_status_code`.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_trace.h`
- Purpose: tracepoint declarations for common Tx, Rx, and xmit events in the iavf driver.
- Important symbols: `iavf_trace()` and `iavf_trace_enabled()` abstract tracepoint naming; event classes `iavf_tx_template`, `iavf_rx_template`, and `iavf_xmit_template` back concrete events like `iavf_clean_tx_irq`, `iavf_clean_rx_irq`, and `iavf_xmit_frame_ring`.
- Dependencies/configuration: kernel tracepoint infrastructure via `<linux/tracepoint.h>` and `<trace/define_trace.h>`.
- Integration role: used in `iavf_txrx.c` to instrument descriptor cleanup and transmit submission without scattering PF/VF-specific tracepoint names.
- Risks: trace payloads deliberately expose raw pointers (`ring`, `desc`, `skb`, `buf`); useful for debugging, but interpretation requires matching live kernel state.
- Study notes: event classes mirror the fast-path function names, so tracing aligns closely with the Tx/Rx state machines.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_txrx.c`
- Purpose: core Tx/Rx datapath implementation: descriptor allocation/free, NAPI polling, checksum/hash/VLAN processing, adaptive interrupt moderation, DMA mapping, TSO/checksum offload, and Rx timestamp extraction.
- Important symbols: `iavf_clean_tx_irq()` and `iavf_clean_rx_irq()` are the main completion loops; `iavf_update_itr()` implements adaptive interrupt throttling; `iavf_flex_rx_tstamp()` extracts Rx hardware timestamps from flex descriptors; `iavf_tso()`, `iavf_tx_enable_csum()`, `iavf_create_tx_ctx()`, and `iavf_tx_map()` build Tx context/data descriptors.
- Dependencies/configuration: depends on descriptor/layout macros from `iavf_type.h` and `iavf_txrx.h`, register macros from `iavf_register.h`, `libeth/libie` helpers for Rx queues and packet-type parsing, tracepoints, and optional PTP helpers.
- Integration role: this is the runtime bridge between kernel networking APIs (`napi`, `skb`, GRO, netdev queues) and VF hardware queues/MMIO doorbells. It also consumes PTP state by checking `ring->flags & IAVF_TXRX_FLAGS_HW_TSTAMP` and `ring->ptp`.
- Risks: multiple concurrency/ordering points rely on barriers (`dma_rmb`, `smp_rmb`, `smp_mb`, `wmb`); Rx timestamping only works on flex descriptors and only if cached PHC time stays fresh; DMA map failure path is manual and easy to regress; tunneling/TSO logic has many protocol branches and fallback paths.
- Study notes: read the Rx path in order `iavf_clean_rx_irq()` -> `iavf_extract_*_rx_fields()` -> `iavf_process_skb_fields()` -> `iavf_receive_skb()`. For Tx, read `iavf_xmit_frame_ring()` -> offload prep -> `iavf_tx_map()`. This file is where most performance-sensitive behavior lives.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_txrx.h`
- Purpose: shared Tx/Rx constants, ring/container structures, descriptor-count helpers, and public datapath prototypes.
- Important symbols: interrupt/ITR constants (`IAVF_ITR_*`, `IAVF_ITR_DYNAMIC`), Tx flags, `struct iavf_tx_buffer`, `struct iavf_ring`, `struct iavf_ring_container`, `iavf_xmit_descriptor_count()`, `iavf_maybe_stop_tx()`, and `iavf_chk_linearize()`.
- Dependencies/configuration: pulls in `libie` packet-type constants and references `struct iavf_ptp *` for Rx timestamp integration.
- Integration role: defines the in-memory queue state shared between fast path, interrupt moderation logic, PTP, and virtchnl queue configuration.
- Risks: `struct iavf_ring` multiplexes Tx and Rx state via unions and flag bits, so misuse across directions is easy; queue accounting (`next_to_use`/`next_to_clean`) and descriptor availability math are central correctness points.
- Study notes: understanding `struct iavf_ring` is prerequisite for both `iavf_txrx.c` and `iavf_virtchnl.c`, because queue setup/configuration feeds directly into these fields.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_type.h`
- Purpose: low-level hardware/descriptor ABI definitions and core hardware metadata structures.
- Important symbols: `IAVF_DESC_UNUSED`, `struct iavf_hw`, `struct iavf_rx_desc`, `struct iavf_tx_desc`, `struct iavf_tx_context_desc`, and the many descriptor bit masks for legacy/flex Rx and Tx context/data encoding.
- Dependencies/configuration: includes status, osdep, register, adminq, and device-id headers; uses kernel bit macros and fixed-size little-endian fields.
- Integration role: canonical descriptor/register ABI used heavily by `iavf_txrx.c`; also defines `struct iavf_eth_stats` used in virtchnl completion.
- Risks: descriptor bit definitions are shared truth for both legacy and flex formats; any mismatch with hardware layout breaks parsing/encoding silently. The file mixes old and new descriptor styles, so readers must track which path uses which mask family.
- Study notes: use this as the reference when decoding `FIELD_GET(...)` and `le64_get_bits(...)` calls in the datapath.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_types.h`
- Purpose: PTP-specific driver state definitions introduced for the newer PTP support.
- Important symbols: `struct iavf_ptp_aq_cmd` is a flex-array queued virtchnl request; `struct iavf_ptp` holds wait queue, negotiated caps, `ptp_clock_info`, command list, cached PHC time, timestamp config, and synchronization primitives.
- Dependencies/configuration: uses `virtchnl` PTP types and kernel PTP clock APIs.
- Integration role: embedded into the adapter and referenced from Rx rings for timestamp extension and from virtchnl code for command queueing/completion.
- Risks: the file self-includes `"iavf_types.h"` under its own include guard, which is harmless because of the guard but looks suspicious and may be an accidental include typo; `phc_time_ready` is a single-bit flag coordinating waitqueue wakeups, so ordering with completions matters.
- Study notes: pair this state layout with `iavf_ptp.c` and the PTP branches in `iavf_virtchnl.c` to understand ownership and lifetime.

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_virtchnl.c`
- Purpose: VF control-plane messaging over virtchnl: PF communication helpers, capability negotiation, queue configuration, VLAN/MAC/filter management, QoS/channel controls, PTP capability/time messaging, and asynchronous completion handling.
- Important symbols: `iavf_send_pf_msg()` is the central send wrapper; `iavf_poll_virtchnl_msg()` supports blocking version/config fetches; `iavf_send_vf_ptp_caps_msg()`/`iavf_get_vf_ptp_caps()` negotiate PTP; `iavf_configure_queues()` propagates Rx PTP flags; `iavf_virtchnl_send_ptp_cmd()` drains the queued PTP AQ list; `iavf_virtchnl_completion()` is the large state machine for all async replies/events.
- Dependencies/configuration: depends on `virtchnl` opcodes/structs, admin queue helpers, many adapter flags/state bits/macros from headers not shown, optional `CONFIG_PTP_1588_CLOCK`, and kernel synchronization primitives.
- Integration role: orchestrates nearly all non-fast-path behavior. For PTP specifically, it negotiates caps, enables queue-level Rx timestamp flags, services queued time-read commands, and updates cached PHC time on completion.
- Risks: `adapter->current_op` serializes most control traffic, so any missed reset to `VIRTCHNL_OP_UNKNOWN` can stall the control plane; many request builders split oversized payloads manually; completion handling is broad and stateful, making regression risk high around resets and rejected PF operations.
- Study notes: for this subset, the most relevant control flow is PTP-related: capability request -> completion updates `adapter->ptp.hw_caps` -> `iavf_ptp_process_caps()` -> queue config sets `VIRTCHNL_PTP_RX_TSTAMP` -> time reads complete via `iavf_virtchnl_ptp_get_time()`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/Makefile`
- Purpose: kbuild recipe for the sibling Intel `ice` driver, listing object composition and config-gated source inclusion.
- Important symbols/configuration: `obj-$(CONFIG_ICE) += ice.o`; `ice-$(CONFIG_PTP_1588_CLOCK) += ice_ptp.o ice_ptp_hw.o ice_dpll.o ice_tspll.o`; additional feature gates for SR-IOV, DCB, XDP sockets, switchdev, GNSS, and hwmon.
- Dependencies/configuration: uses standard kernel kbuild variables and `subdir-ccflags-y += -I$(src)`.
- Integration role: build-system evidence that Intel Ethernet drivers in this tree treat PTP as a config-gated feature set; useful context when comparing iavf’s own `CONFIG_PTP_1588_CLOCK` guards.
- Risks: none in runtime logic here, but object lists are ABI/build critical; misplaced config gating would change feature presence in the built module.
- Study notes: this file is only build metadata for `ice`, not `iavf`, so it is contextual rather than directly part of the VF datapath/control flow above.
