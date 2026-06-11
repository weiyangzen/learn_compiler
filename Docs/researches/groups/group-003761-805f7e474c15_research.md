## `sources/bpf-next/include/linux/hfs_common.h`
- Purpose: shared on-disk format definitions for HFS and HFS+, including superblocks, B-tree keys/records, catalog/extents/attributes layouts, and filesystem magic/constants.
- Important symbols: block/magic constants (`HFS_MDB_BLK`, `HFSPLUS_VOLHEAD_SIG`), CNID constants, filename/string structs (`hfs_name`, `hfsplus_unistr`), fork/extent structs, classic HFS metadata (`hfs_mdb`) and HFS+ volume header (`hfsplus_vh`), catalog/extents/attr keys and record unions, and many bitfield macros for volume/file flags.
- Dependencies/integration: uses kernel endian types (`__be16/__be32/__be64`), `__packed`, and `struct_group_attr`; this header is ABI-like for filesystem parsing and serialization, so field order/packing is critical for block I/O code.
- Risks: duplicated protocol knowledge and dense constant space make misuse easy; endian conversion is entirely caller-side; variable-length “key”/“string” records require careful size calculations; any layout drift would corrupt on-disk interoperability.
- Study notes: treat this as the canonical HFS/HFS+ wire-format contract; focus on how catalog keys differ between HFS and HFS+, how forks/extents are embedded, and which fields are fixed-size versus length-prefixed.

## `sources/bpf-next/include/linux/hid-debug.h`
- Purpose: debugfs-facing HID debug API, enabled only under `CONFIG_DEBUG_FS`.
- Important symbols: dump helpers (`hid_dump_input`, `hid_dump_report`, `hid_dump_device`, `hid_dump_field`), lifecycle hooks (`hid_debug_register`, `hid_debug_unregister`, `hid_debug_init/exit`), event push (`hid_debug_event`), and `struct hid_debug_list` with kfifo, async notification, list node, and read mutex.
- Dependencies/integration: includes `linux/kfifo.h`; interfaces are meant to plug into HID core/driver debugfs infrastructure. In non-debug builds every API becomes a no-op macro.
- Risks: the `hid_resolv_usage()` stub becomes `do { } while (0)` in the `#else` branch even though the real function returns `char *`; callers must be compiled only in contexts that ignore the return when debugfs is disabled.
- Study notes: this file is mostly a compile-time feature gate; the interesting runtime state is the per-reader FIFO/async list shape in `hid_debug_list`.

## `sources/bpf-next/include/linux/hid-over-i2c.h`
- Purpose: protocol definitions for HID-over-I2C transport.
- Important symbols: report/power/opcode enums, report packet header (`struct hidi2c_report_packet`), packet length helpers, command bit masks, and `struct hidi2c_dev_descriptor` describing register addresses and descriptor/report sizes.
- Dependencies/integration: depends on `linux/bits.h` and little-endian scalar types; intended for transport drivers that build command packets and parse the HID-I2C device descriptor directly from hardware.
- Risks: all fields are little-endian and packed; incorrect use of `HIDI2C_PACKET_LEN`/`HIDI2C_DATA_LEN` will desynchronize transfers. There is a duplicated `#define HIDI2C_CMD_OPCODE`, which is harmless here but signals maintenance sloppiness.
- Study notes: the protocol uses compact bit-packed command words plus an optional third byte for report IDs `>= 15`; that sentinel path is worth tracing in implementation files.

## `sources/bpf-next/include/linux/hid-over-spi.h`
- Purpose: protocol definitions for HID-over-SPI transport.
- Important symbols: input/output report type enums, power states, packed input/output body headers, size macros, and `struct hidspi_dev_descriptor` with report lengths, fragment size, and identifiers.
- Dependencies/integration: uses `linux/bits.h` and `linux/types.h`; transport code will use the header masks (`HIDSPI_INPUT_HEADER_*`) and packed body structures to marshal SPI payloads.
- Risks: input header encodes report length in units of 4 bytes and supports fragmentation; consumers must respect fragment boundaries and sync constant checks. `struct hidspi_dev_descriptor` is not explicitly `__packed`, so layout depends on natural alignment matching the protocol expectation.
- Study notes: unlike HID-I2C, SPI protocol explicitly models fragmented input bodies and several response-specific report types, so parsing logic likely lives one layer above standard HID report handling.

## `sources/bpf-next/include/linux/hid-roccat.h`
- Purpose: small kernel-internal interface for ROCCAT HID devices exposing a userspace event/report channel.
- Important symbols: ioctl `ROCCATIOCGREPSIZE`, and kernel-only hooks `roccat_connect`, `roccat_disconnect`, `roccat_report_event`.
- Dependencies/integration: includes `linux/hid.h` and `linux/types.h`; intended for ROCCAT-specific HID drivers to register a class device/minor and forward report events.
- Risks: interface is thin and relies on integer `minor` identity across calls; callers must keep report sizes and lifetime consistent with the backing char device implementation.
- Study notes: this is just a front-door declaration layer; the real behavior is defined by the implementation behind those connect/report hooks.

## `sources/bpf-next/include/linux/hid-sensor-hub.h`
- Purpose: public kernel API for HID sensor hub core and sensor clients, especially the IIO-facing sensor stack.
- Important symbols: metadata structs (`hid_sensor_hub_attribute_info`, `sensor_hub_pending`, `hid_sensor_hub_device`, `hid_sensor_hub_callbacks`, `hid_sensor_common`), callback registration APIs, synchronous/asynchronous raw reads, feature get/set helpers, and common attribute helpers like `hid_sensor_parse_common_attributes`.
- Dependencies/integration: depends on HID core, sensor usage IDs, IIO, triggers, completions, mutexes, and workqueues; this is the central contract between the generic HID sensor hub core and per-sensor drivers.
- Risks: `sensor_hub_pending` suggests only one outstanding sync read slot per hub device; concurrency and callback ordering matter. Raw-value reads and scale/exponent conversions are caller-visible correctness points, especially with signed extension and HID unit exponent encoding.
- Study notes: `hid_sensor_convert_exponent()` is the key inline normalization helper; `hid_sensor_common` shows what “common attributes” mean operationally: poll interval, report/power state, sensitivity, latency, trigger, and timestamp scaling.

## `sources/bpf-next/include/linux/hid-sensor-ids.h`
- Purpose: exhaustive table of HID sensor usage IDs, units, and common property selectors used by sensor hub code and drivers.
- Important symbols: sensor collection/usages for accelerometer, ALS, proximity, pressure, temperature, humidity, gyro, orientation, time, unit encodings, common property IDs, batch mode/report state/power state enums, and custom sensor field macros.
- Dependencies/integration: pure macro header consumed by HID sensor parsing and IIO sensor drivers; pairs directly with `hid-sensor-hub.h`.
- Risks: correctness depends on exact numeric values from the HID sensor spec; typo risk is visible (`HID_USAGE_SENSOR_PROY_POWER_STATE`, `HID_USAGE_SENSOR_DATA_FIELE_TIME_SINCE_SYS_BOOT`) and should make readers cautious when grepping or adding new usages.
- Study notes: use this as a vocabulary map when reading sensor drivers; property selectors and data modifiers are especially important for matching report fields to configuration/state.

## `sources/bpf-next/include/linux/hid.h`
- Purpose: main internal HID core API and data model: descriptor parsing, reports/fields/usages, device/driver registration, low-level transport hooks, input integration, hidraw/hiddev/debug plumbing, and quirk handling.
- Important symbols: parser item/tag constants; usage-page constants; core structs (`hid_item`, `hid_global`, `hid_local`, `hid_collection`, `hid_usage`, `hid_field`, `hid_report`, `hid_report_enum`, `hid_input`, `hid_battery`, `hid_device`, `hid_parser`, `hid_driver`, `hid_ll_driver`); connect/quirk/group flags; helper APIs for parsing, report submission, raw requests, mapping input usages, power/idle handling, and driver registration.
- Dependencies/integration: pulls in generic kernel infrastructure plus `uapi/linux/hid.h` and `linux/hid_bpf.h`; this header is the nexus tying transports, specialized HID drivers, input, hidraw/hiddev, battery reporting, debugfs, and optional BPF interception together.
- Risks: many contracts are subtle: report sizes are in bits, report IDs may be implicit zero, callbacks run in mixed contexts, and `hid_device_io_start/stop` guard event delivery during probe/remove. ABI-like internal structs are large and heavily shared, so field semantics matter for concurrency and lifetime.
- Study notes: the most useful reading path is `hid_device` -> `hid_report_enum` -> `hid_report` -> `hid_field` -> `hid_usage`, then `hid_driver`/`hid_ll_driver` callbacks to see where transport, parsing, and driver policy split.

## `sources/bpf-next/include/linux/hid_bpf.h`
- Purpose: HID-BPF interface definitions for attaching BPF logic to HID events, report-descriptor fixups, and raw/output requests.
- Important symbols: user-visible `struct hid_bpf_ctx`; internal dispatch abstraction `struct hid_ops`; attach-point bundle `struct hid_bpf_ops`; per-device state `struct hid_bpf`; dispatch/connect/fixup prototypes; configuration limits like `HID_BPF_MAX_PROGS_PER_DEV`.
- Dependencies/integration: depends on BPF core, SRCU, mutexes, HID report/request enums from `uapi/linux/hid.h`, and plugs directly into `struct hid_device` via `struct hid_bpf` in `hid.h`.
- Risks: comments explicitly frame the top part as user-facing API, so field changes are compatibility-sensitive. Callback return values can rewrite sizes or short-circuit core processing, which makes ordering and validation security-critical.
- Study notes: distinguish public attach callbacks (`hid_device_event`, `hid_rdesc_fixup`, `hid_hw_request`, `hid_hw_output_report`) from internal dispatch helpers; `source` tagging is a notable design point for attributing requests.

## `sources/bpf-next/include/linux/hidden.h`
- Purpose: apply GCC hidden symbol visibility for position-independent kernel code to avoid GOT-based external symbol accesses.
- Important symbols: single `#pragma GCC visibility push(hidden)`.
- Dependencies/integration: compiler-specific header used as part of a visibility push/pop include pattern elsewhere.
- Risks: by itself this changes compilation state, so ordering and matching pop are essential; misuse can silently alter linkage semantics.
- Study notes: this is build/toolchain plumbing, not runtime logic.

## `sources/bpf-next/include/linux/hiddev.h`
- Purpose: kernel-side hiddev declarations layered on top of the userspace UAPI.
- Important symbols: `struct hiddev` state (minor, existence/open flags, waitqueue, HID pointer, list bookkeeping, initialization flag) and connect/disconnect/event/report hooks, with stubs when `CONFIG_USB_HIDDEV` is off.
- Dependencies/integration: includes `uapi/linux/hiddev.h`; integrates HID core event flow with the hiddev compatibility character device.
- Risks: feature-disabled stubs return `-1` for connect, so callers must treat hiddev as optional. State fields imply independent existence/open lifetime and linked-list concurrency via `list_lock`.
- Study notes: hiddev is legacy compared with hidraw; this header mainly shows the shape of the compatibility shim.

## `sources/bpf-next/include/linux/hidraw.h`
- Purpose: kernel-side hidraw declarations for raw HID userspace access.
- Important symbols: `struct hidraw`, `struct hidraw_report`, `struct hidraw_list` ring buffer state, and init/connect/disconnect/report-event hooks with `CONFIG_HIDRAW` stubs.
- Dependencies/integration: includes `uapi/linux/hidraw.h`; used by HID core to push raw reports into per-open buffered readers with async notification support.
- Risks: fixed-size per-reader ring (`HIDRAW_BUFFER_SIZE`) implies overflow/drop behavior in implementation; revoked/open/exist states require careful synchronization across disconnect and read paths.
- Study notes: compared with hiddev, hidraw keeps transport payloads opaque and centers on buffering/report delivery rather than semantic field decoding.

## `sources/bpf-next/include/linux/highmem-internal.h`
- Purpose: internal implementation layer for highmem mapping APIs, with separate behavior for `CONFIG_KMAP_LOCAL` and `CONFIG_HIGHMEM`.
- Important symbols: low-level mapping hooks (`__kmap_local_*`, `kmap_high`, `kunmap_high`, `__kmap_to_page`), exported inline wrappers (`kmap`, `kunmap`, `kmap_local_page`, `kmap_atomic`, `kunmap_atomic`, `kunmap_local`), and helper accounting like `nr_free_highpages()`.
- Dependencies/integration: depends on page/folio primitives, preemption and pagefault control, architecture hooks from `asm/highmem.h`, and fixmap/pkmap address ranges.
- Risks: semantics vary sharply by config: highmem mappings may sleep, local mappings are stack-ordered, atomic mappings disable faults and preemption/migration. Mis-nesting `kunmap_local`/`kunmap_atomic` is explicitly invalid.
- Study notes: this is the mechanical core behind `highmem.h`; the key conceptual split is global long-lived `kmap()` versus CPU-local temporary `kmap_local_*()` and deprecated `kmap_atomic()`.

## `sources/bpf-next/include/linux/highmem.h`
- Purpose: documented public highmem API wrapper plus generic helpers for clearing/copying/memcpying pages and folios through temporary mappings.
- Important symbols: API docs for `kmap`, `kunmap`, `kmap_local_page`, `kmap_local_folio`, `kmap_atomic`; generic helpers like `clear_user_highpage(s)`, `copy_user_highpage`, `copy_highpage`, `memcpy_page/folio`, `memset_page`, `memcpy_to/from_page/folio`, `folio_zero_*`, and `folio_release_kmap`.
- Dependencies/integration: includes MM/cacheflush/KMSAN/uaccess/hardirq and `highmem-internal.h`; used broadly by MM and filesystems to safely manipulate pages regardless of highmem configuration.
- Risks: many helpers assume offsets/ranges validated with `VM_BUG_ON`; some flush dcache, some do not; large folio support on partial-kmap/highmem paths requires chunked loops and careful offset math.
- Study notes: this header is valuable because it documents intended usage patterns, especially why `kmap_atomic()` is deprecated and how highmem-safe folio/page copy helpers are composed from `kmap_local_*()`.

## `sources/bpf-next/include/linux/highuid.h`
- Purpose: UID/GID conversion helpers for legacy 16-bit interfaces and filesystems that store 16-bit IDs.
- Important symbols: overflow globals (`overflowuid/gid`, `fs_overflowuid/gid`), defaults, `high2low*`/`low2high*` macros under `CONFIG_UID16`, `SET_UID/GID`, filesystem-specific `fs_high2lowuid/gid`, and split helpers `low_16_bits`/`high_16_bits`.
- Dependencies/integration: type-only header used by syscalls/filesystems that must bridge kernel `uid_t/gid_t` and narrower on-disk or old-ABI forms.
- Risks: conversion is macro-based and size-sensitive; silent overflow collapses to configurable overflow IDs rather than failing. Behavior changes materially with `CONFIG_UID16`.
- Study notes: separate “old syscall ABI compatibility” from “filesystem 16-bit storage” logic; both use overflow sentinels but for different consumers.

## `sources/bpf-next/include/linux/hil.h`
- Purpose: protocol/specification header for HP-HIL devices, including wire encoding, loop commands, identify/describe records, locale tables, keycode maps, and poll record formats.
- Important symbols: timing constants, bit-position enums for wire and packet layouts, error/control bits, `hil_packet`, `enum hil_command`, many `HIL_IDD_*`/`HIL_EXD_*` parser macros, locale map, keycode tables for sets 1 and 3, and poll-record flags.
- Dependencies/integration: includes `asm/types.h`; meant for HIL controller/MLC drivers and input translation layers.
- Risks: extremely macro-heavy parsing with pointer arithmetic on packet arrays; several helpers assume callers pass correctly ordered/unpacked packet buffers. One macro references `HIL_IDD_IOD_NPROMPT_MASK`, which is not defined in this file, so consumers must verify build context.
- Study notes: this file is equal parts protocol constants and decoding cookbook; the IDD/EXD macros are the most important for understanding device capability discovery.

## `sources/bpf-next/include/linux/hil_mlc.h`
- Purpose: internal API/state definitions for the HP-HIL Master Link Controller state machine.
- Important symbols: state-engine actions (`enum hilse_act`), callback type `hilse_func`, node descriptor `struct hilse_node`, backend method types (`hil_mlc_cts/out/in`), per-device info buffers, serio mapping, and the large `struct hil_mlc` with semaphores, packet queues, device maps, serio endpoints, and tasklet.
- Dependencies/integration: builds on `linux/hil.h`, time, interrupts, semaphores, serio, and lists; this is the controller-side orchestrator sitting between low-level SDC/MLC transport and serio/input exposure.
- Risks: state machine uses integer node indices and multiple branch targets (`good/bad/ugly`), so debugging flow is nontrivial. Shared mutable fields for inbound/outbound packets, device discovery, and serio mapping imply heavy locking/lifetime sensitivity.
- Study notes: `hil_mlc` is the central object; understand its transport callbacks, semaphores, discovery bookkeeping, and how serio devices are mapped from discovered HIL devices.

## `sources/bpf-next/include/linux/hisi_acc_qm.h`
- Purpose: common infrastructure header for HiSilicon accelerator queue manager devices, covering MMIO register layout, mailbox/doorbell protocols, debug/error structures, PF/VF/SR-IOV state, queue pair objects, and exported control helpers.
- Important symbols: many register offsets/bitfields (`QM_*`, `AXUSER_*`, doorbell/mailbox/cache/shaper constants), state enums (`qm_state`, `qp_state`, hardware versions, function types, capability bits), major structs (`hisi_qm`, `hisi_qp`, `qm_debug`, `hisi_qm_err_*`, cap tables, DMA buffers, reserved xQC buffers), parameter setters (`vfs_num_set`, `mode_set`), list helpers, and a broad API surface for init/start/stop/reset/SR-IOV/debug/algorithm registration/SGL mapping.
- Dependencies/integration: pulls in PCI, module/debugfs, DMA, iopoll, IDR, workqueues, UACCE, crypto-registration hooks, VFIO migration hooks, and device-specific queue/control structure types declared elsewhere.
- Risks: this is hardware-contract-heavy and concurrency-heavy: resets, PM, SR-IOV, mailbox, queue ownership, and error isolation all coexist. Many structure members refer to opaque types defined elsewhere (`qm_sqc`, `qm_cqc`, `qm_eqe`, etc.), so correct memory layout is externally constrained.
- Study notes: read this in layers: hardware registers/protocol, persistent device object `hisi_qm`, per-queue object `hisi_qp`, then exported lifecycle/control APIs. The inline module-param validators show supported runtime knobs.

## `sources/bpf-next/include/linux/hmm-dma.h`
- Purpose: helper API for mapping arrays of HMM PFNs into DMA addresses.
- Important symbols: `struct hmm_dma_map` with IOVA state, PFN list, DMA list, and entry size; allocation/free routines; per-index map/unmap helpers.
- Dependencies/integration: depends on DMA mapping and forward declarations for DMA IOVA and P2P DMA map state; intended as a bridge from HMM page discovery to DMA-ready address lists.
- Risks: entry sizing is caller-provided, so allocation and index arithmetic must stay consistent with whatever higher-level structure consumes `dma_list`. P2P DMA mapping adds topology-dependent failure modes.
- Study notes: this is a narrow utility layer; pair it conceptually with `hmm.h` page-state discovery.

## `sources/bpf-next/include/linux/hmm.h`
- Purpose: public HMM page-fault/range-tracking API definitions for devices mirroring or accessing process memory.
- Important symbols: `enum hmm_pfn_flags`, helpers `hmm_pfn_to_page/phys/map_order`, `struct hmm_range`, `hmm_range_fault()`, and timeout constant `HMM_RANGE_DEFAULT_TIMEOUT`.
- Dependencies/integration: depends on MM and `mmu_interval_notifier`; this is the interface device drivers use to snapshot CPU page tables and optionally fault pages in.
- Risks: the bitfield combines input requests and output state in one word, including sticky flags preserved across calls; callers must respect notifier sequencing and lock requirements documented in comments.
- Study notes: understand the PFN word format first: validity, writability, errors, P2P, DMA-mapped stickiness, and map order. `struct hmm_range` shows the minimum state needed to perform and validate a range fault.

## `sources/bpf-next/include/linux/host1x.h`
- Purpose: main public API for NVIDIA Host1x infrastructure: clients, channels, syncpoints, jobs, buffer objects, logical devices, and memory contexts.
- Important symbols: class enum, BO cache and BO ops/types (`host1x_bo`, `host1x_bo_mapping`, cache helpers), client ops and `struct host1x_client`, syncpoint APIs, channel APIs, `struct host1x_job` and relocation model, logical driver/device registration (`host1x_driver`, `host1x_device`), client registration helpers, and optional IOMMU-backed `host1x_memory_context`.
- Dependencies/integration: ties together device model, DMA fences, DMA-buf attachments, IOMMU groups, Host1x scheduler/syncpoint engine, and per-client buffer-object caching.
- Risks: job submission involves multiple lifetime domains: pinned BO mappings, syncpoints/fences, copied gather buffers, optional memory contexts, and timeout recovery. Cache entries are explicitly not auto-evicted, so caller release discipline matters.
- Study notes: the architecture is layered: client registration -> resource acquisition (channel/syncpoints) -> BO pinning -> job submission -> fence completion. `host1x_job` is the core execution contract.

## `sources/bpf-next/include/linux/host1x_context_bus.h`
- Purpose: tiny declaration header for the Host1x context-device bus.
- Important symbols: `host1x_context_device_bus_type` under `CONFIG_TEGRA_HOST1X_CONTEXT_BUS`.
- Dependencies/integration: device-model hook used only when the context bus feature is enabled.
- Risks: none in this header beyond config-guarded availability.
- Study notes: this is just a bus-type export point.

## `sources/bpf-next/include/linux/hp_sdc.h`
- Purpose: API and register definitions for the HP System Device Controller/i8042 variant used with HIL and timers on supported HP hardware.
- Important symbols: IRQ hook registration APIs, transaction struct and queueing helpers, transaction action flags (`HP_SDC_ACT_*`), SDC status/register/bitfield/command constants, HIL data mangling constants, and the main controller state `hp_i8042_sdc`.
- Dependencies/integration: depends on interrupts, timers, timekeeping, architecture hardware headers, and HIL support. It bridges IRQ/tasklet-driven SDC I/O with higher HIL and keyboard/timer consumers.
- Risks: transaction sequencing is specialized and flag-heavy; comments warn about illegal flag combinations. The central controller struct contains multiple lock domains (`ibf_lock`, `lock`, `rtq_lock`, `hook_lock`) plus IRQ/NMI callbacks, so context correctness is crucial.
- Study notes: read the command/register section as a hardware programming reference, then map it to `hp_sdc_transaction` and the queued I/O model in `hp_i8042_sdc`.

## `sources/bpf-next/include/linux/hpet.h`
- Purpose: register layout and bit definitions for HPET plus minimal allocation helpers.
- Important symbols: MMIO register struct `struct hpet` and nested timer struct, capability/config bit masks, `struct hpet_data`, `hpet_reserve_timer()`, and `hpet_alloc()`.
- Dependencies/integration: extends `uapi/linux/hpet.h`; used by HPET driver/kernel time infrastructure and possibly misc users of timer allocation.
- Risks: `struct hpet` models a hardware MMIO block including flexible-array timers; consumers must map it with correct width/endianness expectations. Timer availability is tracked in a bitmask inside `hpet_data`.
- Study notes: this is mostly a hardware register map plus a small resource-tracking wrapper.

## `sources/bpf-next/include/linux/hrtimer.h`
- Purpose: primary high-resolution timer API surface and inline helpers for expiration management, starting/canceling/restarting timers, querying remaining time, sleep helpers, and high-res feature gates.
- Important symbols: `enum hrtimer_mode`, `struct hrtimer_sleeper`, expiry setters/getters, `hrtimer_start*`, cancel APIs, remaining-time helpers, `hrtimer_active/is_queued/callback_running/update_function`, forwarding helpers, nanosleep/schedule timeout APIs, CPU hotplug hooks, and `hrtimer_highres_enabled()`.
- Dependencies/integration: builds on the hrtimer type/definition headers, timerqueue, per-cpu tick devices, RT configuration, and timerfd integration.
- Risks: mode bits combine relativity, pinning, soft/hard IRQ execution, and lazy rearm semantics. `hrtimer_update_function()` is only safe for non-enqueued timers, and several behaviors differ materially under `CONFIG_HIGH_RES_TIMERS` and `CONFIG_PREEMPT_RT`.
- Study notes: this header is API-first; pair it with `hrtimer_types.h` and `hrtimer_defs.h` to understand the object model and with `hrtimer_rearm.h` for deferred rearm behavior.

## `sources/bpf-next/include/linux/hrtimer_api.h`
- Purpose: compatibility/include convenience wrapper for `linux/hrtimer.h`.
- Important symbols: single include of `linux/hrtimer.h`.
- Dependencies/integration: pure forwarding header.
- Risks: none in the file itself.
- Study notes: useful only for include graph hygiene.

## `sources/bpf-next/include/linux/hrtimer_defs.h`
- Purpose: internal structural definitions for hrtimer clock bases and per-CPU timer bases.
- Important symbols: alignment macro `__hrtimer_clock_base_align`, `struct hrtimer_clock_base`, `enum hrtimer_base_type`, and `struct hrtimer_cpu_base` with lock, active base mask, high-res/deferred-rearm bookkeeping, next-expiry pointers, and the array of clock bases.
- Dependencies/integration: uses `ktime`, timerqueue, seqlock, per-CPU call-single data, and optional RT/high-res fields.
- Risks: these are hot-path scheduler/timekeeping structures; cacheline alignment and field semantics matter. Cross-CPU enqueue/dequeue correctness depends on the base metadata being kept coherent.
- Study notes: `hrtimer_cpu_base` shows how one CPU tracks multiple logical clocks and both hard and soft next-expiry state.

## `sources/bpf-next/include/linux/hrtimer_rearm.h`
- Purpose: deferred hrtimer rearm support, primarily as thread-flag driven helpers when `CONFIG_HRTIMER_REARM_DEFERRED` is enabled.
- Important symbols: `__hrtimer_rearm_deferred()`, `hrtimer_test_and_clear_rearm_deferred_tif()`, `TIF_REARM_MASK`, `hrtimer_rearm_deferred_user_irq()`, `hrtimer_rearm_deferred_tif()`, `hrtimer_rearm_deferred()`, and `hrtimer_test_and_clear_rearm_deferred()`.
- Dependencies/integration: depends on thread flags and irq-entry/user-exit paths; designed to integrate with scheduler and syscall/user return machinery.
- Risks: correctness relies on interrupts-disabled contexts and exact flag handling. The fast paths are aggressively optimized around TIF checks, so misuse outside documented contexts would be subtle.
- Study notes: this is specialized scheduler/timekeeping glue; the key idea is postponing expensive timer reprogramming until safe exit points.

## `sources/bpf-next/include/linux/hrtimer_types.h`
- Purpose: core hrtimer object type definitions.
- Important symbols: `enum hrtimer_restart` and `struct hrtimer` containing timerqueue node, base pointer, queue/relative/soft/hard/lazy state bits, soft expiry, and private callback pointer.
- Dependencies/integration: depends on basic timerqueue types and is used by all higher hrtimer APIs.
- Risks: callback pointer is marked `__private`, indicating direct access is discouraged; flags encode execution semantics and are consumed deeply by the timer core.
- Study notes: this is the minimal object model; compare with `hrtimer_defs.h` for where timers live.

## `sources/bpf-next/include/linux/hsi/hsi.h`
- Purpose: full core API for the HSI subsystem, covering board data, clients, ports, controllers, configuration, asynchronous messages, eventing, and registration.
- Important symbols: configuration/status/event enums, `struct hsi_channel`, `hsi_config`, `hsi_board_info`, `hsi_client`, `hsi_client_driver`, `hsi_msg`, `hsi_port`, `hsi_controller`, registration/claim/release APIs, DT client helpers, and client-facing inline wrappers (`hsi_setup`, `hsi_flush`, `hsi_async_read/write`, `hsi_start_tx/stop_tx`).
- Dependencies/integration: depends on device model, scatter-gather, notifier chains, lists, modules, mutexes, and optional OF/boardinfo support. It defines both provider-side and client-side contracts.
- Risks: sharing and claiming ports is explicit and enforced; many inline APIs return `-EACCES` if the client has not claimed the port. `struct hsi_msg` ownership/lifetime depends on async completion and optional destructor semantics.
- Study notes: the subsystem model is controller -> ports -> clients -> async messages. `struct hsi_port` callback table is the provider implementation seam.

## `sources/bpf-next/include/linux/hsi/ssi_protocol.h`
- Purpose: small protocol helper API for SSI/SSIP slave support layered on HSI clients.
- Important symbols: no-op inline `ssip_slave_put_master()`, plus declarations for `ssip_slave_get_master`, start/stop TX, reset event, running-state query, and wake-test control.
- Dependencies/integration: includes `linux/hsi/hsi.h`; this is an add-on protocol contract rather than core HSI.
- Risks: asymmetry is visible: `put_master()` is empty while `get_master()` is external, so reference/lifetime rules must be defined entirely by implementation.
- Study notes: treat this as a narrow protocol shim for master/slave coordination.

## `sources/bpf-next/include/linux/hte.h`
- Purpose: generic Hardware Timestamp Engine subsystem API for providers and consumers.
- Important symbols: edge and callback-return enums, timestamp/clock structs (`hte_ts_data`, `hte_clk_info`), callback typedefs, line descriptor structs (`hte_line_attr`, `hte_ts_desc`), provider ops/chip abstraction (`hte_ops`, `hte_chip`), and consumer/provider APIs guarded by `CONFIG_HTE`.
- Dependencies/integration: depends on the device model, OF phandle translation, and a subsystem-private `hte_device`; it mediates between timestamp-capable hardware blocks and consumers that want edge timestamps.
- Risks: consumer callbacks have split execution models: primary callback must not sleep, secondary may. Provider translation hooks (`xlate_of`, `xlate_plat`, `match_from_linedata`) define the identity model, so mismatches there would surface as wrong-line timestamps.
- Study notes: this header cleanly separates provider registration/push from consumer acquisition/request/enable paths; `hte_ts_desc` is the key token passed across the subsystem boundary.
