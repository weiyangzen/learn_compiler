## `sources/bpf-next/include/linux/rmap.h`
Purpose: public reverse-mapping interface for MM, covering anon-vma topology, folio mapcount accounting, rmap walk helpers, and unmap/migrate hooks. Important symbols: `struct anon_vma`, `struct anon_vma_chain`, `enum ttu_flags`, `rmap_t`, `struct page_vma_mapped_walk`, `struct rmap_walk_control`, plus many `folio_*_rmap*()` and `folio_try_*_anon_rmap*()` helpers.
Dependencies/integration: tightly coupled to `struct folio`, `vm_area_struct`, page-table levels, `mm_id`, TLB/unmap paths, hugepage support, GUP-fast barriers, and `mm/rmap.c`. Risks/study notes: heavy config splitting (`CONFIG_MMU`, `CONFIG_MM_ID`, THP, hugetlb); many helpers rely on exact lock/precondition contracts and mapcount invariants, so study comments around exclusivity, DMA pinning, and memory-ordering before using.

## `sources/bpf-next/include/linux/rmi.h`
Purpose: core public definitions for Synaptics RMI4 input devices, their transport abstraction, driver hooks, and platform data overrides. Important symbols: sensor/gpio/power/SPI platform-data structs, `struct rmi_function_descriptor`, `struct rmi_transport_dev`, `struct rmi_transport_ops`, `struct rmi_driver`, `struct rmi_device`, and `struct rmi_driver_data`.
Dependencies/integration: bridges bus transports (`i2c`/`spi`-style via `struct device`) to input subsystem objects and IRQ handling, with per-function metadata discovered from the RMI page description table. Risks/study notes: platform data can override firmware-reported behavior substantially; `rmi_driver_data` packs IRQ bookkeeping and FIFO state, so lifetime and synchronization around attention data are central.

## `sources/bpf-next/include/linux/rndis.h`
Purpose: constant catalog for the RNDIS protocol: versions, message types, status codes, medium types, packet filters, and OIDs. Important symbols are all numeric protocol constants such as `RNDIS_MSG_*`, `RNDIS_STATUS_*`, `RNDIS_OID_*`, and related media/minipo rt flags.
Dependencies/integration: this is a protocol ABI header consumed by USB/network drivers implementing or talking to RNDIS devices. Risks/study notes: correctness here is numeric/ABI-level rather than algorithmic; note the apparent alias `RNDIS_STATUS_WW_INDICATION` to `RDIA_SPECIFIC_INDICATION`, which is visible but not defined in this file.

## `sources/bpf-next/include/linux/rodata_test.h`
Purpose: tiny feature-gated declaration for the read-only data self-test. Important symbols: `rodata_test()` real declaration under `CONFIG_DEBUG_RODATA_TEST`, stubbed to no-op otherwise.
Dependencies/integration: callers can invoke it unconditionally without scattering config guards. Risks/study notes: no behavior here beyond build-time gating; implementation lives elsewhere.

## `sources/bpf-next/include/linux/rolling_buffer.h`
Purpose: API for a producer/consumer rolling buffer built from folio queues, with an `iov_iter` tracking unread data and snapshot support. Important symbols: `struct rolling_buffer`, `struct rolling_buffer_snapshot`, mark bits `ROLLBUF_MARK_1/2`, and functions `rolling_buffer_init/make_space/load_from_ra/append/delete_spent/clear`.
Dependencies/integration: depends on `folio_queue`, `iov_iter`, readahead, and folio batches, so it sits in buffered I/O or cache-streaming code paths. Risks/study notes: comments state the buffer must never be empty, which is a key invariant for concurrent head/tail updates; snapshot semantics deserve attention if readers race with producers.

## `sources/bpf-next/include/linux/root_dev.h`
Purpose: exposes kernel root-device constants and the global `ROOT_DEV`. Important symbols: enum values `Root_NFS`, `Root_CIFS`, `Root_Generic`, `Root_RAM0`, each built from `MKDEV(...)`, plus `extern dev_t ROOT_DEV`.
Dependencies/integration: used by early boot / rootfs selection code. Risks/study notes: this is ABI-lite boot plumbing; values are encoded device numbers, not strings.

## `sources/bpf-next/include/linux/rpmb.h`
Purpose: public interface for Replay Protected Memory Block devices, including transport description, device objects, and frame format. Important symbols: `enum rpmb_type`, `struct rpmb_descr`, `struct rpmb_dev`, `struct rpmb_frame`, request constants like `RPMB_WRITE_DATA`, and registration/routing helpers.
Dependencies/integration: binds block-storage-backed secure partitions to generic kernel consumers via `struct device`, with config stubs under `CONFIG_RPMB`. Risks/study notes: `struct rpmb_frame` is wire-format sensitive with big-endian fields and fixed sizes; `route_frames` is the main trust boundary and must preserve request/response lengths exactly.

## `sources/bpf-next/include/linux/rpmsg.h`
Purpose: core rpmsg bus API defining devices, endpoints, drivers, endian conversion helpers, and send/register primitives. Important symbols: `struct rpmsg_channel_info`, `struct rpmsg_device`, `struct rpmsg_endpoint`, `struct rpmsg_driver`, callbacks `rpmsg_rx_cb_t`/`rpmsg_flowcontrol_cb_t`, and APIs like `rpmsg_create_ept`, `rpmsg_send`, `rpmsg_register_device`.
Dependencies/integration: sits above rpmsg transports and below drivers; uses `device` model, krefs, mutexes, poll, and `uapi/linux/rpmsg.h`. Risks/study notes: endpoint lifetime and callback swapping are synchronization-sensitive; config-off stubs warn aggressively and return `-ENXIO`, so callers must tolerate absent rpmsg support.

## `sources/bpf-next/include/linux/rpmsg/byteorder.h`
Purpose: endian conversion helpers for rpmsg’s transport-defined integer wrappers. Important symbols: `rpmsg_is_little_endian()`, `__rpmsg16_to_cpu`, `__cpu_to_rpmsg16`, and 32/64-bit variants.
Dependencies/integration: used by rpmsg core and protocol headers, wrapping `__rpmsg*` types from UAPI. Risks/study notes: transport endianness can differ from host endianness, so code must use these helpers instead of raw casts.

## `sources/bpf-next/include/linux/rpmsg/mtk_rpmsg.h`
Purpose: MediaTek-specific rpmsg/remoteproc glue for IPI-backed messaging. Important symbols: `ipi_handler_t`, `struct mtk_rpmsg_info`, and `mtk_rpmsg_create_rproc_subdev()` / `mtk_rpmsg_destroy_rproc_subdev()`.
Dependencies/integration: ties a `platform_device` and remoteproc subdevice to platform-supplied IPI registration/send hooks. Risks/study notes: name service support is optional via `ns_ipi_id`; ownership of handler registration is platform-defined.

## `sources/bpf-next/include/linux/rpmsg/ns.h`
Purpose: rpmsg name-service message ABI and registration hook for dynamic channel discovery. Important symbols: packed `struct rpmsg_ns_msg`, `enum rpmsg_ns_flags`, `RPMSG_NS_ADDR`, and `rpmsg_ns_register_device()`.
Dependencies/integration: builds on rpmsg core plus rpmsg byteorder types; received announcements create/destroy rpmsg channel devices. Risks/study notes: struct packing and wrapped-endian fields matter for wire compatibility.

## `sources/bpf-next/include/linux/rpmsg/qcom_glink.h`
Purpose: Qualcomm GLINK-specific rpmsg helper declarations. Important symbols: `qcom_glink_ssr_notify()`, opaque `struct qcom_glink_smem`, and SMEM register/unregister helpers guarded by config.
Dependencies/integration: used by Qualcomm remoteproc/rpmsg stacks for subsystem restart notification and SMEM-backed link setup. Risks/study notes: config-off paths silently noop or return `NULL`, so callers must branch on availability.

## `sources/bpf-next/include/linux/rpmsg/qcom_smd.h`
Purpose: Qualcomm SMD-backed rpmsg edge registration interface. Important symbols: opaque `struct qcom_smd_edge` and `qcom_smd_register_edge()` / `qcom_smd_unregister_edge()`.
Dependencies/integration: a thin adapter layer between device-tree-described edges and the rpmsg transport implementation. Risks/study notes: like GLINK, config-off stubs return `NULL`/noop.

## `sources/bpf-next/include/linux/rseq.h`
Purpose: high-level kernel-side restartable sequences control for registration state, slowpath handling, signal delivery, scheduler events, fork/exec reset, and optional slice extension hooks. Important symbols: `rseq_v2()`, `rseq_handle_slowpath()`, `rseq_signal_deliver()`, `rseq_sched_switch_event()`, `rseq_force_update()`, `rseq_alloc_align()`, plus debug/slice-extension entry points.
Dependencies/integration: depends on task-local `current->rseq`, scheduler context switches, generic entry/TIF behavior, signals, KVM guest transitions, and UAPI `struct rseq`. Risks/study notes: semantics change materially between ABI v1/v2 and across configs (`CONFIG_GENERIC_ENTRY`, `CONFIG_RSEQ_SLICE_EXTENSION`); many helpers assume exact call sites in scheduler/exit-to-user code.

## `sources/bpf-next/include/linux/rseq_entry.h`
Purpose: low-level fast/slow path implementation details for updating userspace rseq state on kernel exit paths, including stats, tracing, critical-section fixup, and slice-extension grant logic. Important symbols: `struct rseq_stats`, `rseq_stat_inc`, tracepoint helpers, `rseq_update_user_cs()`, `rseq_set_ids_get_csaddr()`, `rseq_update_usr()`, `rseq_exit_to_user_mode_restart()`, and slice-extension helpers/macros.
Dependencies/integration: deeply tied to `uaccess`, pt_regs, generic entry, static keys, pagefault disabling, tracepoints, scheduler TIF state, and task `rseq_data`. Risks/study notes: this header contains real executable logic with fault labels and user-memory access; security-sensitive checks around `abort_ip` signature validation and fatal-state handling are the key study area.

## `sources/bpf-next/include/linux/rseq_types.h`
Purpose: type definitions backing per-task rseq state and optional MM-CID state. Important symbols: `struct rseq_event`, `struct rseq_ids`, `union rseq_slice_state`, `struct rseq_slice`, `struct rseq_data`, and under `CONFIG_SCHED_MM_CID`, `struct sched_mm_cid`, `struct mm_cid_pcpu`, `struct mm_mm_cid`.
Dependencies/integration: consumed by scheduler, rseq core, and MM CID management; layout comments show some fields are ordered for atomic/packed access. Risks/study notes: bitfield-like packing is done manually via unions and adjacent bytes, so layout assumptions are important.

## `sources/bpf-next/include/linux/rslib.h`
Purpose: public API for the generic Reed-Solomon codec library. Important symbols: `struct rs_codec`, `struct rs_control`, encode/decode entry points for 8-bit and 16-bit data widths, `init_rs_gfp()`, `init_rs_non_canonical()`, `free_rs()`, and inline `rs_modnn()`.
Dependencies/integration: used by ECC-capable subsystems; configuration gates which encoder/decoder variants are available. Risks/study notes: callers must match symbol width/polynomial/root parameters correctly; `rs_modnn()` embodies Galois-field-specific reduction, not normal modulo arithmetic.

## `sources/bpf-next/include/linux/rtc.h`
Purpose: core RTC subsystem API covering time conversion helpers, class ops, rtc device/timer state, IRQ delivery, device registration, alarms, offsets, and optional nvmem/sysfs hooks. Important symbols: `struct rtc_class_ops`, `struct rtc_timer`, `struct rtc_device`, timestamp constants, `rtc_read_time/set_time`, alarm and IRQ helpers, and `rtc_timer_*()` APIs.
Dependencies/integration: central header for RTC drivers and core, using device model, cdev, workqueues, timerqueue/hrtimer, NVMEM, and UAPI `linux/rtc.h`. Risks/study notes: `rtc_device` is state-heavy and mixes locking, IRQ state, alarm emulation, and time-range metadata; `set_offset_nsec` comments explain tricky bus/RTC scheduling assumptions that matter for driver correctness.

## `sources/bpf-next/include/linux/rtc/ds1286.h`
Purpose: register map and bit definitions for the DS1286 RTC. Important symbols: register offsets like `RTC_SECONDS`, alarm wildcard `RTC_ALARM_DONT_CARE`, month bits `RTC_EOSC/RTC_ESQW`, and command bits `RTC_TDF`..`RTC_TE`.
Dependencies/integration: consumed by the chip driver and possibly platform code. Risks/study notes: pure hardware-definition header; alarm semantics depend on top two bits being set.

## `sources/bpf-next/include/linux/rtc/ds1307.h`
Purpose: minimal platform-data definition for DS1307-family trickle charger setup. Important symbols: `DS1307_TRICKLE_CHARGER_*` flags and `struct ds1307_platform_data`.
Dependencies/integration: passed into the DS1307 driver to override hardware charger configuration. Risks/study notes: bitwise composition matters; no validation is present here.

## `sources/bpf-next/include/linux/rtc/ds1685.h`
Purpose: extensive DS1685/DS17x85-family RTC hardware definition and platform data header. Important symbols: `struct ds1685_priv`, `struct ds1685_rtc_platform_data`, a large register/bit catalog, model IDs, NVRAM sizing macros, and `ds1685_rtc_poweroff()`.
Dependencies/integration: used by the DS1685 driver with platform devices, `rtc_device`, optional direct/indirect register access, and model-specific config via Kconfig macros. Risks/study notes: this file encodes many model-dependent address differences and feature exclusions, so build config changes the ABI surface seen by driver code.

## `sources/bpf-next/include/linux/rtc/m48t59.h`
Purpose: platform data and register definitions for the M48T59 RTC family. Important symbols: register offsets/flags, chip-type constants `M48T59RTC_TYPE_*`, and `struct m48t59_plat_data` with byte access callbacks and year offset.
Dependencies/integration: driver relies on platform-supplied register access functions and pre-mapped I/O. Risks/study notes: century handling (`M48T59_WDAY_CB/CEB`) and `yy_offset` are explicit platform policy points.

## `sources/bpf-next/include/linux/rtc/rtc-omap.h`
Purpose: single-function declaration for programming OMAP RTC-assisted power-off. Important symbol: `omap_rtc_power_off_program(struct device *dev)`.
Dependencies/integration: platform-specific helper likely used by OMAP power-management code. Risks/study notes: no contract details are visible here beyond device-based entry.

## `sources/bpf-next/include/linux/rtmutex.h`
Purpose: public RT mutex data structures and API, including PI-enabled lock objects, initialization, lock/unlock variants, and lockdep integration. Important symbols: `struct rt_mutex_base`, `struct rt_mutex`, `RT_MUTEX_HAS_WAITERS`, `rt_mutex_owner()`, `rt_mutex_init`, lock/trylock/interruptible/killable/unlock APIs.
Dependencies/integration: uses raw spinlocks, waiter RB trees, task ownership, hrtimer sleepers, and optional debug/lockdep. Risks/study notes: owner pointer may be bit-tagged with waiter state, so direct reads require masking via helpers; base vs full `rt_mutex` layering matters.

## `sources/bpf-next/include/linux/rtnetlink.h`
Purpose: core RTNL API for sending notifications, locking global/per-net network configuration, and common dump/helper interfaces. Important symbols: `rtnetlink_send`, `rtnl_notify`, `rtnl_lock/unlock`, `ASSERT_RTNL`, RCU dereference helpers under RTNL, `struct ndo_fdb_dump_context`, `ndo_dflt_*` helpers, and `rtnl_notify_needed()`.
Dependencies/integration: central to netdevice configuration and rtnetlink message flow, interacting with net namespaces, netlink sockets, RCU, and optional small-RTNL debugging. Risks/study notes: locking model is the main contract; many helpers assume RTNL or per-net RTNL is held and encode that into debug checks.

## `sources/bpf-next/include/linux/rtsx_common.h`
Purpose: tiny common header for Realtek card-reader drivers. Important symbols: driver-name strings, `RTSX_REG_PAIR`, SSC-depth/card-selection constants, and `struct rtsx_slot` with `card_event` callback.
Dependencies/integration: shared by PCI and possibly platform/card-function pieces. Risks/study notes: mostly naming/constants; `struct rtsx_slot` suggests multiple child functions hang off a shared controller.

## `sources/bpf-next/include/linux/rtsx_pci.h`
Purpose: large PCIe Realtek card-reader hardware/API header covering register maps, DMA formats, PHY/power/tuning constants, controller state, ops table, and exported driver helpers. Important symbols: massive register/bit definitions, `struct pcr_ops`, `struct rtsx_cr_option`, `struct rtsx_hw_param`, `struct rtsx_pcr`, PID/version macros, and APIs like `rtsx_pci_write_register`, `rtsx_pci_send_cmd`, `rtsx_pci_dma_transfer`, `rtsx_pci_switch_clock`.
Dependencies/integration: ties PCI resources, DMA buffers, completions, delayed work, OCP handling, PHY access, and SD/MS card logic into one controller abstraction. Risks/study notes: this is register-heavy and stateful; controller behavior depends on chip ID/version, optional ops hooks, and many bitfields, so study should focus on `struct rtsx_pcr` ownership/state transitions and command/DMA submission paths.

## `sources/bpf-next/include/linux/rtsx_usb.h`
Purpose: USB variant of the Realtek card-reader interface, with command framing, endpoint protocol, register maps, controller state, and helper APIs. Important symbols: `struct rtsx_ucr`, endpoint/vendor request constants, command-packet field offsets, many register/bit definitions, and APIs like `rtsx_usb_send_cmd`, `rtsx_usb_transfer_data`, `rtsx_usb_switch_clock`, plus inline LED/error-clear helpers.
Dependencies/integration: binds USB bulk/control transfers to similar SD/MS register engines used by the PCI variant. Risks/study notes: command buffer layout is protocol-critical and manually encoded; there is visible duplication with PCI register semantics but not identical numbering or access patterns.

## `sources/bpf-next/include/linux/rv.h`
Purpose: runtime-verification monitor framework types for deterministic automata, optional LTL and hybrid automata monitors, and optional reactors. Important symbols: monitor-scope constants, `struct da_monitor`, `struct ltl_monitor`, `struct ha_monitor`, `union rv_task_monitor`, `struct rv_reactor`, `struct rv_monitor`, and register/unregister/react APIs.
Dependencies/integration: gated heavily by `CONFIG_RV*`, using bitmaps, timers/hrtimers, task monitor slots, debugfs dentries, and optional reactor callbacks. Risks/study notes: state representation is compact and config-dependent; `rv_ltl_valid_state()`/`rv_ltl_all_atoms_known()` are simple but rely on fixed bitmap-size assumptions.

## `sources/bpf-next/include/linux/rw_hint.h`
Purpose: kernel enum wrapper for block write-lifetime hints mirrored from UAPI. Important symbols: packed `enum rw_hint` values `WRITE_LIFE_*` and `WRITE_LIFE_HINT_NR`, plus static size assertion.
Dependencies/integration: couples kernel-internal hint handling to `fcntl` UAPI constants. Risks/study notes: explicit 1-byte enum size is enforced, so this is ABI/layout sensitive.

## `sources/bpf-next/include/linux/rwbase_rt.h`
Purpose: PREEMPT_RT shared base for rwlock/rwsem-style reader-writer primitives implemented atop rtmutex and reader counters. Important symbols: `READER_BIAS`, `WRITER_BIAS`, `struct rwbase_rt`, initializer macros, and lock-state helpers `rw_base_is_locked`, `rw_base_is_write_locked`, `rw_base_is_contended`.
Dependencies/integration: included by RT implementations of `rwlock` and `rwsem`. Risks/study notes: semantics hinge on bias encoding in `atomic_t readers`; contended/locked checks are value-based, not waiter-queue based.

## `sources/bpf-next/include/linux/rwlock.h`
Purpose: generic rwlock API surface layered over arch or debug implementations, defining init macros and the user-facing read/write lock/unlock variants. Important symbols: `rwlock_init`, `read_lock`, `write_lock`, `*_irqsave`, `*_bh`, `read_trylock`, `write_trylock`, and `rwlock_is_contended`.
Dependencies/integration: must be included only from spinlock headers; delegates to `_raw_*` APIs and arch lock operations with lockdep annotations. Risks/study notes: debug vs non-debug paths differ materially; direct include is forbidden and enforced.

## `sources/bpf-next/include/linux/rwlock_api_smp.h`
Purpose: SMP/debug implementation glue for rwlock raw APIs, including prototypes, optional inlining redirection, and preemption/irq/lockdep wrappers. Important symbols: `_raw_read_lock`/`_raw_write_lock` families, `__raw_*` inline implementations, and `_raw_write_trylock_irqsave`.
Dependencies/integration: sits between high-level rwlock macros and low-level arch `do_raw_*` primitives, with lockdep and preemption management. Risks/study notes: lock-acquire/release side effects explicitly manipulate preemption and interrupt state, so pairing rules are strict.

## `sources/bpf-next/include/linux/rwlock_rt.h`
Purpose: PREEMPT_RT rwlock API mapping traditional rwlock calls onto RT reader/writer primitives. Important symbols: `rwlock_init`, `rt_read_lock`/`rt_write_lock` declarations, and inline `read_lock`/`write_lock`/unlock wrappers plus `write_trylock_irqsave`.
Dependencies/integration: used when `CONFIG_PREEMPT_RT` replaces raw rwlock semantics with sleepable RT-aware behavior. Risks/study notes: irqsave flags become dummy `0`; callers expecting classic hard-IRQ-disabling semantics need to understand this semantic shift.

## `sources/bpf-next/include/linux/rwlock_types.h`
Purpose: type and initializer definitions for `rwlock_t`, split between classic raw-lock implementation and PREEMPT_RT `rwbase_rt` backing. Important symbols: `rwlock_t`, `__RW_LOCK_UNLOCKED`, `DEFINE_RWLOCK`, and `RW_DEP_MAP_INIT`.
Dependencies/integration: included from spinlock type headers; selects layout based on `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_SPINLOCK`, and lockdep. Risks/study notes: `rwlock_t` layout changes substantially across configs, so code must treat it opaquely.

## `sources/bpf-next/include/linux/rwsem.h`
Purpose: public read-write semaphore API and type definitions, with distinct classic and PREEMPT_RT implementations plus guard helpers. Important symbols: `struct rw_semaphore`, `DECLARE_RWSEM`, `init_rwsem`, `rwsem_is_locked`, `down_read/down_write`, trylock/killable/interruptible variants, `up_read/up_write`, `downgrade_write`, nested-lock variants, and lock-guard macros.
Dependencies/integration: central sleeping reader-writer lock used across the kernel; classic path uses atomic counts/owner/waiter list and optional optimistic spinning, RT path uses `rwbase_rt`. Risks/study notes: ownership/contended semantics differ across RT vs non-RT builds; this header also exposes many lockdep-aware helper forms, so the chosen API variant affects correctness diagnostics.
