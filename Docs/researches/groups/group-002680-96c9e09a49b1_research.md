## `sources/bpf-next/drivers/net/fddi/skfp/skfddi.c`
- Purpose: PCI/netdev glue for the SysKonnect FDDI adapter. It owns probe/remove, netdevice ops, IRQ entry, TX/RX skb handling, DMA mapping, and the OS-facing callbacks required by the legacy SysKonnect hardware/SMT module.
- Important symbols/config: `VERSION`, `boot_msg`, `skfddi_pci_tbl`, `skfp_netdev_ops`, `skfp_init_one`, `skfp_open/close`, `skfp_interrupt`, `skfp_send_pkt`, `send_queued_packets`, `ResetAdapter`, and the exported `mac_drv_*`/`dma_*` hooks consumed by the hardware module. `MEM_MAPPED_IO`, `DUMPPACKETS`, `DRIVERDEBUG`, `ESS` alter behavior.
- Dependencies: Linux PCI/netdev/DMA APIs plus many opaque hardware-module entry points (`mac_drv_init`, `hwm_tx_init`, `fddi_isr`, `init_smt`, `smt_online`, etc.) and register macros from `h/*`.
- Integration role: This is the top-level runtime bridge between the kernel networking stack and the proprietary/legacy FDDI hardware module. It allocates coherent memory for descriptors/shared state, translates skbs to DMA, delivers received frames to the stack, and routes adapter events into SMT reset/state flows.
- Risks:
  - `smc->os.pdev = *pdev;` copies a full `struct pci_dev` by value and later uses `&smc->os.pdev.dev` for DMA APIs; that is an unusual and likely fragile ownership model.
  - `skfp_ctl_get_stats()` returns `MacStat` cast to `struct net_device_stats *` and even writes placeholder `port_bs_flag` values; the large real stats path is disabled with `#if 0`.
  - TX/RX DMA paths do not check mapping failures.
  - `skfp_ctl_set_mac_address()` does not validate the new address itself; it assumes callers provide a valid unicast FDDI address.
  - `CheckSourceAddress()` does byte-wise tests with odd integer casts/indexing and is easy to misread or misuse.
- Study notes: Trace lifecycle as `skfp_init_one -> skfp_driver_init -> skfp_open -> init_smt/smt_online`; then follow interrupt-driven callbacks into `llc_restart_tx`, `mac_drv_tx_complete`, `mac_drv_rx_complete`, and reset requests via `drv_reset_indication`.

## `sources/bpf-next/drivers/net/fddi/skfp/smt.c`
- Purpose: Implements the SMT agent and frame handling for FDDI station management: NIF/SIF/ECF/RDF processing, periodic maintenance, parameter encoding/decoding, neighbor tracking, and PMF/SRF-related helpers.
- Important symbols/config: `SMT_TID_MAGIC`, `smt_agent_init`, `smt_agent_task`, `smt_event`, `smt_received_pack`, `smt_send_frame`, `smt_send_nif`, `smt_send_ecf`, `smt_send_sif_config`, `smt_send_sif_operation`, `smt_build_frame`, `smt_get_tid`, `smt_swap_para`. Behavior is heavily compiled by `SLIM_SMT`, `BOOT`, `ESS`, `SBA`, `CONCENTRATOR`, `LITTLE_ENDIAN`, `USE_CAN_ADDR`.
- Dependencies: Deeply tied to `struct s_smc` MIB/state-machine fields and external services such as `queue_event`, `smt_srf_event`, `mac_update_counter`, `smt_get_mbuf`, `smt_send_mbuf`, `pcm/ecm/cfm/rmt`, and optional ESS/SBA modules.
- Integration role: This is the FDDI management-plane engine. Drivers hand SMT/NSA/local frames here; this code updates MIB state, emits replies/events, and periodically checks neighbor/LEM/error conditions.
- Risks:
  - Endianness handling is manual and format-string driven; mistakes in `smt_pdef`/`smt_string_swap` can silently corrupt protocol fields.
  - Address comparisons use unaligned `u_short` casts over byte arrays.
  - Frame parsing trusts many opaque structure layouts and uses pointer walking over variable-length parameters.
  - Neighbor expiration and duplicate-address logic is time-based and stateful; regressions here would be hard to validate without hardware.
- Study notes: The most useful path is `smt_received_pack()` because it shows class/type dispatch, version validation, mandatory parameter checks, NIF-based UNA/DNA maintenance, and when replies or RDF rejections are generated.

## `sources/bpf-next/drivers/net/fddi/skfp/smtdef.c`
- Purpose: Defines default SMT/CMT timing/MIB values and reset-time initialization for `struct s_smc`.
- Important symbols/config: timing macros `TTMS/TTS/TTUS`, many `DEFAULT_*` constants, `smt_reset_defaults`, `smt_init_mib`, `smt_set_mac_opvalues`, `smt_fixup_mib`, `set_min_max`. Optional `ESS`, `SBA`, `TAG_MODE`, `SLIM_SMT` blocks extend initialization.
- Dependencies: Relies on `struct s_smc`, FDDI MIB layouts, `smt_get_time`, `smt_init_sba`, and `AIX_EVENT`.
- Integration role: Called during driver init/reset to repopulate configuration defaults before `init_smt()` starts the state machines.
- Risks:
  - `level == 0` does a broad `memset` across most of `struct s_smc`, preserving only OS/HW prefixes; this assumes exact structure layout and is brittle.
  - Several operational timer/MAC values are stored as negated “BCLK” quantities; callers must respect that encoding.
  - OEM/user data and ESS/SBA defaults are compile-time controlled, so behavior can vary substantially by build.
- Study notes: This file is the baseline for all later SMT behavior; compare `level 0` versus nonzero resets to understand what state survives adapter reopen/reset.

## `sources/bpf-next/drivers/net/fddi/skfp/smtinit.c`
- Purpose: Central SMT subsystem bootstrap.
- Important symbols/config: `init_smt`, `set_oem_spec_val`, global `debug` under `DEBUG && !DEBUG_BRD`, `OEMID` macro handling `MULT_OEM`.
- Dependencies: Calls many external init/state-machine functions: `init_fddi_driver`, `smt_set_mac_opvalues`, `ev_init`, `smt_init_evc`, `smt_timer_init`, `smt_agent_init`, `pcm_init`, `ecm_init`, `cfm_init`, `rmt_init`, and `PNMI_INIT`.
- Integration role: Converts a reset/default-populated `s_smc` into a live station by wiring MIB pointers, applying OEM policy, initializing hardware, and kicking all control state machines.
- Risks:
  - Assumes `smc->mib.p[]` and `smc->y[]` stay layout-compatible; pointer initialization happens here rather than in the MIB reset code.
  - OEM-specific behavior is minimal and hardcoded; only IBM currently changes connection policy.
- Study notes: The startup order matters: hardware init precedes event/timer/state-machine activation, then each machine is stepped once, then the SMT agent timer is armed.

## `sources/bpf-next/drivers/net/fddi/skfp/smttimer.c`
- Purpose: Small delta-queue timer scheduler used by the SMT subsystem.
- Important symbols/config: `smt_timer_init`, `smt_timer_start`, `smt_timer_stop`, `smt_timer_done`, `smt_force_irq`, private `timer_done`.
- Dependencies: Uses external hardware timer hooks `hwt_init`, `hwt_start`, `hwt_stop`, `hwt_read` and emits `timer_event()` callbacks.
- Integration role: Provides relative-time scheduling for SMT/state-machine events independently of the Linux generic timer APIs.
- Risks:
  - Queue correctness depends on `tm_delta` bookkeeping and `timer_done()` being called before insertion for correction.
  - Time resolution is quantized to 16 microseconds via `time /= 16`, so caller units must match expectations.
- Study notes: The structure is a standard ordered delta list: first timer drives the hardware timer, expirations consume elapsed time, and completed timers dispatch tokens via `timer_event()`.

## `sources/bpf-next/drivers/net/fddi/skfp/srf.c`
- Purpose: Implements SMT Status Report Frame logic and its holdoff/threshold state machine.
- Important symbols/config: `smt_init_evc`, `smt_srf_event`, `smt_send_srf`, `clear_all_rep`, `clear_reported`, `evc_inits`, thresholds `THRESHOLD_2/32`. Excluded when `SLIM_SMT` or `BOOT` is set.
- Dependencies: Depends on event-condition variables in the MIB, `smt_build_frame`, `smt_add_para`, `smt_send_frame`, `smt_get_time`, and `smt_set_timestamp`.
- Integration role: Aggregates condition/event changes from SMT/MAC/PORT logic into standards-style SRF multicast notifications with rate limiting.
- Risks:
  - Uses a fixed `smc->evcs` layout tied to `evc_inits`; mismatches between array sizing and initialization are guarded only by panic checks.
  - Condition/event reporting semantics are subtle: deasserted conditions clear later, repeated events toggle “multiple” bits, and timing behavior changes by state.
- Study notes: `smt_srf_event()` is the key function; it both mutates condition/event bookkeeping and drives the three-state SRF throttling FSM.

## `sources/bpf-next/drivers/net/fjes/Makefile`
- Purpose: Kbuild manifest for the FUJITSU Extended Socket driver.
- Important symbols/config: `obj-$(CONFIG_FUJITSU_ES) += fjes.o` and `fjes-objs := fjes_main.o fjes_hw.o fjes_ethtool.o fjes_trace.o fjes_debugfs.o`.
- Dependencies: Build is gated by `CONFIG_FUJITSU_ES`; debugfs code is always in the object list but internally compiled out under `CONFIG_DEBUG_FS`.
- Integration role: Defines the module composition and makes trace/debugfs support part of the driver build.
- Risks: None in logic; the main point is that tracing and debugfs are separate translation units, so tracepoint headers must remain include-safe.
- Study notes: This driver is split cleanly into control-plane (`fjes_main`), hardware/transport (`fjes_hw`), observability (`fjes_trace`, `fjes_debugfs`), and ethtool.

## `sources/bpf-next/drivers/net/fjes/fjes.h`
- Purpose: Driver-wide public header for the FUJITSU Extended Socket netdevice layer.
- Important symbols/config: `struct fjes_adapter`, timing constants like `FJES_TX_RETRY_INTERVAL`, `FJES_IRQ_WATCH_DELAY`, debugfs stubs, and exported globals `fjes_driver_name`, `fjes_driver_version`, `fjes_support_mtu`.
- Dependencies: Includes ACPI and `fjes_hw.h`; `struct fjes_adapter` embeds NAPI, work items, workqueues, a `struct fjes_hw`, and optional debugfs dentries.
- Integration role: Shared state contract between `fjes_main.c`, `fjes_ethtool.c`, and `fjes_debugfs.c`.
- Risks: Many async paths share flags/bitmasks in `struct fjes_adapter`; correctness depends on workqueue/locking discipline implemented elsewhere.
- Study notes: Read this first for the driver’s software architecture: one adapter object owns all work items and the embedded hardware object.

## `sources/bpf-next/drivers/net/fjes/fjes_debugfs.c`
- Purpose: Debugfs reporting for per-endpoint status.
- Important symbols/config: `fjes_debug_root`, `ep_status_string[]`, `fjes_dbg_status_show`, `fjes_dbg_adapter_init/exit`, `fjes_dbg_init/exit`. Entire file is under `CONFIG_DEBUG_FS`.
- Dependencies: Uses debugfs/seq_file plus hardware helpers `fjes_hw_get_partner_ep_status`, `fjes_hw_epid_is_same_zone`, `fjes_hw_epid_is_shared`.
- Integration role: Exposes a read-only `status` file under a per-adapter directory for inspecting endpoint sharing/zone state.
- Risks:
  - Output indexes from `0` to `max_epid - 1`; any hardware-side out-of-range status would show as a bogus array index in `ep_status_string`.
  - No locking around live hardware/shared-memory reads; debug output may race state changes.
- Study notes: The `status` view is a compact summary of the endpoint-sharing protocol used throughout `fjes_main`/`fjes_hw`.

## `sources/bpf-next/drivers/net/fjes/fjes_ethtool.c`
- Purpose: Ethtool ops for stats, register dump, static link settings, and debug trace dump control.
- Important symbols/config: `struct fjes_stats`, `fjes_gstrings_stats`, `FJES_STATS_LEN`, `fjes_get_ethtool_stats`, `fjes_get_strings`, `fjes_get_regs`, `fjes_set_dump`, `fjes_get_dump_flag`, `fjes_get_dump_data`, `fjes_ethtool_ops`.
- Dependencies: Reads `struct fjes_adapter` and `struct fjes_hw`, register offsets via `rd32()`, and debug mode entry points `fjes_hw_start_debug/stop_debug`.
- Integration role: Surfaces driver metrics and a firmware/hardware trace buffer to standard ethtool tooling.
- Risks:
  - `FJES_STAT("tx_bytes", stats64.rx_bytes)` is almost certainly a bug: the stat label says `tx_bytes` but the offset points to `rx_bytes`.
  - `FJES_STATS_LEN` depends on `netdev` in a macro expansion; it works in `get_sset_count()` but is non-obvious and brittle.
  - Register dump layout is sparse/fixed-width; consumers need to know the index map.
- Study notes: The endpoint stats appended after the generic stats are the best observable map of the share/unshare/interrupt protocol.

## `sources/bpf-next/drivers/net/fjes/fjes_hw.c`
- Purpose: Low-level hardware/resource management for the Extended Socket device: MMIO mapping, reset, command buffers, endpoint buffer allocation, share/unshare requests, interrupt generation, zoning updates, and debug trace mode.
- Important symbols/config: `fjes_support_mtu`, `fjes_hw_init/exit/reset`, `fjes_hw_setup`, `fjes_hw_request_info`, `fjes_hw_register_buff_addr`, `fjes_hw_unregister_buff_addr`, `fjes_hw_raise_interrupt`, EP buffer helpers, and async workers `fjes_hw_update_zone_task` / `fjes_hw_epstop_task`.
- Dependencies: Heavily uses `fjes_regs.h` MMIO definitions, request/response structures from `fjes_hw.h`, vmalloc/page translation helpers, and tracepoints from `fjes_trace.h`.
- Integration role: This is the transport/control backend used by `fjes_main.c`. It owns the memory/register contract with the device and exposes a higher-level API for endpoint sharing and packet ring operations.
- Risks:
  - Uses `__pa()` on `kzalloc`’d command/shared buffers and page-walks `vmalloc` endpoint buffers manually; this assumes the device accepts raw physical addresses and that memory type/contiguity constraints are satisfied page-by-page.
  - `fjes_hw_init()` calls `fjes_hw_setup()` and then unconditionally allocates the trace buffer without checking setup failure before continuing to use `hw`.
  - Many control operations poll with multi-second `msleep()` loops; failures trigger forced interface close/reset rather than fine-grained recovery.
  - Endpoint status and zone transitions are updated across workqueues with mixed mutex/spinlock/bit operations, making races a central maintenance risk.
- Study notes: The core protocol is: request zoning info, allocate per-peer TX/RX buffers, register buffer physical addresses with the device, exchange interrupts, and eventually unshare/stop via workqueue-mediated handshakes.

## `sources/bpf-next/drivers/net/fjes/fjes_hw.h`
- Purpose: Hardware ABI/driver-private contract for the FUJITSU Extended Socket device.
- Important symbols/config: register/timeout constants, EP ring macros, command buffer size macros, request/response unions, `union ep_buffer_info`, `struct ep_share_mem_info`, `struct fjes_hw_info`, `struct fjes_hw`, and all exported hardware helper prototypes.
- Dependencies: Includes netdevice/VLAN/vmalloc support and `fjes_regs.h`.
- Integration role: Defines the memory formats and helper APIs shared by `fjes_hw.c`, `fjes_main.c`, tracing, ethtool, and debugfs.
- Risks:
  - Many fields in MMIO/command/EP structures are little-endian typed but are manipulated directly in host code; callers must preserve the intended ABI.
  - EP ring fullness/emptiness semantics depend on head/tail initialization (`tail = 1`) and bespoke macros, so off-by-one mistakes would be easy.
- Study notes: `union ep_buffer_info.v1i` is the most important data structure: it defines the shared ring header, MAC/MTU/VLAN metadata, and control flags used between endpoints.

## `sources/bpf-next/drivers/net/fjes/fjes_main.c`
- Purpose: Main platform/netdev driver: ACPI discovery, platform device creation, netdevice lifecycle, IRQ dispatch, NAPI RX, TX path, MTU/VLAN handling, and asynchronous recovery/unshare tasks.
- Important symbols/config: module metadata, ACPI matching via `_STR == "Extended Socket"`, `fjes_probe/remove`, `fjes_open/close`, `fjes_xmit_frame`, `fjes_poll`, work handlers (`fjes_force_close_task`, `fjes_tx_stall_task`, `fjes_raise_intr_rxdata_task`, `fjes_watch_unshare_task`, `fjes_irq_watch_task`), and `fjes_netdev_ops`.
- Dependencies: Uses almost every helper from `fjes_hw.c`, plus NAPI, workqueues, ACPI namespace walking, and tracepoints.
- Integration role: This is the top-level Linux driver entry point. It discovers the device through ACPI motherboard resources, initializes the backend, and translates Linux TX/RX/link operations into the endpoint-sharing transport protocol.
- Risks:
  - TX path encodes destination endpoint from a locally administered MAC pattern `02:00:00:00:00:EPID`; anything outside that pattern is silently treated as locally consumed/dropped from the wire perspective.
  - Multicast TX accounting appears wrong: on successful multicast completion it increments `tx_bytes` by `1` instead of `len`.
  - Several recovery paths set `force_reset` and schedule `dev_close()`, so transient hardware issues can collapse the interface.
  - The interrupt watch task disables local IRQs and directly invokes `fjes_intr()`, which is unusual and worth careful review.
- Study notes: Start with `fjes_probe()`, then `fjes_open()`, then follow the steady-state data paths: `fjes_xmit_frame()` for transmit and `fjes_intr() -> fjes_rx_irq() -> fjes_poll()` for receive.

## `sources/bpf-next/drivers/net/fjes/fjes_regs.h`
- Purpose: MMIO register map and bitfield definitions for the Extended Socket device.
- Important symbols/config: register offsets `XSCT_*`, bitfield unions `REG_OWNER_EPID`, `REG_MAX_EP`, `REG_DCTL`, `REG_CR`, `REG_CS`, `REG_ICTL`, interrupt masks `REG_ICTL_MASK_*`, `REG_IS_MASK_*`, and `wr32`/`rd32` helpers.
- Dependencies: Used directly by `fjes_hw.c` and indirectly by ethtool register dumps.
- Integration role: Serves as the ABI boundary between the software driver and the hardware register block.
- Risks:
  - Bitfield layout over `__le32` is compiler/ABI-sensitive; Linux commonly tolerates this in driver-private code, but it is less explicit than mask/shift logic.
  - `wr32`/`rd32` rely on a local variable named `hw`, so they are context-sensitive macros.
- Study notes: The device appears command-driven: request/response buffer addresses are programmed once, then control flows through `XSCT_CR/CS` and interrupt registers.

## `sources/bpf-next/drivers/net/fjes/fjes_trace.c`
- Purpose: Tracepoint compilation unit.
- Important symbols/config: `CREATE_TRACE_POINTS` before including `fjes_trace.h`; excluded under `__CHECKER__`.
- Dependencies: Pulls in `fjes_hw.h` so tracepoint prototypes can reference driver types.
- Integration role: Provides the concrete tracepoint definitions consumed by the rest of the driver.
- Risks: Minimal; correctness depends on `fjes_trace.h` staying self-consistent.
- Study notes: No logic here; all useful content is in the trace header.

## `sources/bpf-next/drivers/net/fjes/fjes_trace.h`
- Purpose: Defines tracepoints for command issuance, buffer share/unshare, debug mode, and stop-request IRQ state transitions.
- Important symbols/config: `TRACE_SYSTEM fjes`, `TRACE_EVENT` blocks for `fjes_hw_issue_request_command`, `fjes_hw_request_info`, share/unshare/debug requests, and `fjes_{txrx_stop_req,stop_req}_irq_{pre,post}`. Includes `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE`.
- Dependencies: Requires types from `fjes_hw.h`, `fjes_regs.h`, and the kernel tracepoint framework.
- Integration role: Instrumentation layer for debugging the endpoint-sharing protocol and hardware command path without altering control flow.
- Risks:
  - Tracepoint payloads expose raw physical addresses, endpoint statuses, and register fields; useful for debug, but high-volume tracing could be noisy.
  - `TRACE_INCLUDE_PATH` is relative and build-system-sensitive.
- Study notes: The trace events mirror the key state transitions in `fjes_hw.c` and `fjes_main.c`; they are the best guide for runtime observability of this driver.
