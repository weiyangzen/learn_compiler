## `sources/bpf-next/include/linux/sysfs.h`
- Purpose: core kernel sysfs interface header defining text/binary attribute descriptors, attribute groups, helper macros, and the public create/remove/update APIs used by subsystems exposing kobjects to userspace.
- Important symbols: `struct attribute`, `struct attribute_group`, `struct bin_attribute`, `struct sysfs_ops`; visibility helpers `DEFINE_SYSFS_*_GROUP_VISIBLE`, `SYSFS_GROUP_VISIBLE`; attribute constructors like `__ATTR*`, `BIN_ATTR*`; permission validator `VERIFY_OCTAL_PERMISSIONS`.
- Configuration/dependencies: behavior splits hard on `CONFIG_SYSFS`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_CFI`; depends on `kernfs`, `kobject`/namespace types, lockdep, mode types, and atomic/kernel utility headers.
- Integration role: wraps kernfs-facing operations (`sysfs_create_*`, `sysfs_remove_*`, group/link ownership changes, notify helpers) so drivers and core objects can publish files, directories, links, and binary blobs with mostly static descriptors.
- Risks/study notes: many APIs become successful no-ops when `CONFIG_SYSFS=n`, which can hide missing error handling; dynamic attributes must use `sysfs_attr_init()`/`sysfs_bin_attr_init()` under lockdep builds; group visibility macros rely on exact callback naming conventions; permission macros reject unsafe/non-monotonic mode layouts at build time.

## `sources/bpf-next/include/linux/syslog.h`
- Purpose: internal kernel syslog action constants and the `do_syslog()` entry point used by printk/log-buffer readers.
- Important symbols: `SYSLOG_ACTION_*` operation numbers, source tags `SYSLOG_FROM_READER` and `SYSLOG_FROM_PROC`, exported waitqueue `log_wait`.
- Dependencies: only `linux/wait.h`; this is a narrow internal API rather than the userspace UAPI layer.
- Integration role: gives printk/logging code and proc/syslog paths a shared opcode set for read/clear/console-control operations.
- Risks/study notes: numeric action values are ABI-relevant inside the kernel/userspace boundary handling path; this file does not encode policy or permission checks, only dispatch vocabulary.

## `sources/bpf-next/include/linux/sysrq.h`
- Purpose: Magic SysRq interface for registering key handlers and invoking emergency/debug actions.
- Important symbols: enable-mask bits like `SYSRQ_ENABLE_LOG`, `SYSRQ_ENABLE_BOOT`; `struct sysrq_key_op` carrying handler/help/action strings and mask; APIs `handle_sysrq()`, `register_sysrq_key()`, `sysrq_mask()`.
- Configuration/dependencies: functionality is compiled out behind `CONFIG_MAGIC_SYSRQ`; stubs return `-EINVAL` or zeroed behavior when disabled.
- Integration role: lets subsystems add or remove SysRq keys and lets low-level input/TTY code trigger handlers.
- Risks/study notes: handler enablement is split between global mask state and per-op `enable_mask`; disabled-build stubs can make registration code compile cleanly while silently disabling feature paths.

## `sources/bpf-next/include/linux/t10-pi.h`
- Purpose: definitions for T10 Protection Information (DIF/PI) formats and reference-tag helpers used by block integrity code.
- Important symbols: `enum t10_dif_type`, `struct t10_pi_tuple`, `struct crc64_pi_tuple`, helpers `full_pi_ref_tag()`, `t10_pi_ref_tag()`, `ext_pi_ref_tag()`, `lower_48_bits()`, escape constants `T10_PI_APP_ESCAPE`/`REF_ESCAPE`.
- Dependencies: block request/queue state from `blk-mq.h`, endian types, `ilog2`, queue logical block size and integrity interval fields.
- Integration role: converts request position and integrity interval into ref tags matching target formatting rules; shared by integrity-generation/verification code.
- Risks/study notes: ref-tag math depends on logical block size or integrity interval exponent, so queue-limit mismatches will corrupt PI interpretation; `t10_pi_ref_tag()` truncates to 32 bits, while CRC64 tuple paths use 48-bit external tags.

## `sources/bpf-next/include/linux/task_io_accounting.h`
- Purpose: per-task accounting payload for character and block I/O statistics.
- Important symbols: `struct task_io_accounting` with `rchar`, `wchar`, `syscr`, `syscw`, `read_bytes`, `write_bytes`, `cancelled_write_bytes`.
- Configuration/dependencies: fields are conditionally present under `CONFIG_TASK_XACCT` and `CONFIG_TASK_IO_ACCOUNTING`; intended to arrive indirectly through `sched.h`.
- Integration role: storage attached to tasks and aggregated elsewhere for `/proc`, taskstats, and accounting consumers.
- Risks/study notes: layout changes with config, so code must not assume all counters exist; `cancelled_write_bytes` is explicitly modeled separately to preserve information about negated writeback.

## `sources/bpf-next/include/linux/task_io_accounting_ops.h`
- Purpose: inline helpers to mutate and aggregate `task_io_accounting`.
- Important symbols: `task_io_account_read/write/cancelled_write()`, `task_io_get_inblock()/oublock()`, `task_io_accounting_init()`, `task_blk_io_accounting_add()`, `task_chr_io_accounting_add()`, `task_io_accounting_add()`.
- Dependencies: `current` and `task_struct` from `sched.h`; `memset`.
- Integration role: gives filesystem/block paths cheap per-task byte accounting and summary aggregation helpers.
- Risks/study notes: operations are plain increments with no locking or atomicity, assuming task-local access patterns; disabled-config variants compile to no-ops/zero, so callers must tolerate accounting being absent.

## `sources/bpf-next/include/linux/task_work.h`
- Purpose: deferred per-task callback API for running small work items in task context.
- Important symbols: `task_work_func_t`, `init_task_work()`, `enum task_work_notify_mode`, `task_work_pending()`, `task_work_add()`, cancel helpers, `task_work_run()`, `exit_task_work()`.
- Dependencies: list/callback infrastructure and `task_struct` fields from `sched.h`.
- Integration role: used by subsystems needing cleanup or notifications tied to a specific task’s return-to-user/exit path.
- Risks/study notes: `task_work_pending()` is only a `READ_ONCE` on `task->task_works`; correctness depends on the deeper task_work implementation. `exit_task_work()` currently just runs pending work for the current task, despite taking a `task` parameter.

## `sources/bpf-next/include/linux/taskstats_kern.h`
- Purpose: kernel-side taskstats support declarations.
- Important symbols: global cache/mutex `taskstats_cache`, `taskstats_exit_mutex`; helper `taskstats_tgid_free()`; hooks `taskstats_exit()` and `taskstats_init_early()`.
- Configuration/dependencies: active only under `CONFIG_TASKSTATS`; depends on taskstats UAPI, `signal_struct`, and slab cache APIs.
- Integration role: provides exit-time accounting/reporting hooks and cache lifetime management for per-thread-group stats.
- Risks/study notes: `taskstats_tgid_free()` only frees `sig->stats` if non-null and assumes allocation source matches `taskstats_cache`; stubs under `CONFIG_TASKSTATS=n` mean callers do not need ifdefs.

## `sources/bpf-next/include/linux/tboot.h`
- Purpose: shared ABI between kernel and Intel TXT `tboot`, including shutdown commands and shared-memory layout.
- Important symbols: shutdown enum values `TB_SHUTDOWN_*`; packed structs `tboot_mac_region`, `tboot_acpi_generic_address`, `tboot_acpi_sleep_info`, `tboot`; UUID macro `TBOOT_UUID`; helpers `tboot_enabled()`, `tboot_probe()`, `tboot_shutdown()`, `tboot_get_dmar_table()`.
- Configuration/dependencies: gated by `CONFIG_INTEL_TXT`; pulls in ACPI types and exposes packed, versioned binary layouts.
- Integration role: kernel TXT/runtime code reads and populates the shared page for suspend/shutdown/MAC-region handling and optional DMAR table substitution.
- Risks/study notes: struct comments document versioned field growth, so layout stability matters; all fields are packed and some are physical addresses, making alignment and width assumptions ABI-sensitive; disabled builds reduce everything to macros/no-ops.

## `sources/bpf-next/include/linux/tc.h`
- Purpose: TURBOchannel bus/device/driver definitions for platform and driver code.
- Important symbols: ROM header offsets (`TC_*`), `struct tcinfo`, `struct tc_bus`, `struct tc_dev`, `struct tc_driver`, ID matching via `struct tc_device_id`, helper `tc_get_speed()`, bus registration APIs.
- Dependencies: generic driver core/device/resource types, compiler helpers, architecture-supplied low-level functions `tc_preadb`, `tc_bus_get_info`, `tc_device_get_irq`.
- Integration role: standardizes enumeration and driver binding for TURBOchannel hardware while leaving some probing mechanics to architecture code.
- Risks/study notes: fixed-size vendor/name/firmware strings imply firmware-format coupling; `tc_get_speed()` derives frequency from `clk_period` using integer arithmetic, so readers should inspect truncation expectations.

## `sources/bpf-next/include/linux/tcp.h`
- Purpose: major internal TCP header defining packet accessors, option/state structures, request sockets, full `tcp_sock`/`tcp_timewait_sock` layouts, and many small helpers.
- Important symbols: header helpers `tcp_hdr()`, `tcp_hdrlen()`, `tcp_optlen()`, `skb_tcp_all_headers()`; option structs `tcp_fastopen_cookie`, `tcp_sack_block`, `tcp_options_received`; socket types `tcp_request_sock`, `tcp_sock`, `tcp_timewait_sock`; TSQ enums/flags; helpers for Fast Open, MSS clamping, socket option setters, and timestamping.
- Configuration/dependencies: extensive dependency surface across skbuff, inet socket layers, timers, cacheline-group macros, BPF, TLS, MPTCP, SMC, TCP_AO/MD5, and UAPI `linux/tcp.h`; many fields are conditionally compiled.
- Integration role: this is a central data-model/inline-API contract for the TCP stack, congestion control, socket options, SYN handling, timewait handling, and BPF/socket extensions.
- Risks/study notes: `struct tcp_sock` is highly layout-sensitive and explicitly tied to cacheline documentation, so field reordering has performance and tooling implications; many helpers are safe in lockless listener contexts because they use `READ_ONCE`; config-dependent fields make out-of-tree code especially fragile if it peeks directly into structs.

## `sources/bpf-next/include/linux/tee_core.h`
- Purpose: generic TEE core API exposed to specific TEE drivers.
- Important symbols: shared-memory flags `TEE_SHM_*`; `struct tee_device`, `tee_driver_ops`, `tee_desc`, `tee_protmem_pool(_ops)`, `tee_shm_pool(_ops)`; lifecycle APIs for device registration, DMA heaps, context open/close, shared-memory allocation/lookup/refcounting, and client UUID calculation.
- Dependencies: device/cdev/idr/kref/scatterlist/dma-buf/UUID infrastructure plus public `tee.h` and client-facing `tee_drv.h`.
- Integration role: specific TEE implementations fill `tee_desc`/`tee_driver_ops`, allocate/register `tee_device`, and rely on common context/shm/bookkeeping provided here.
- Risks/study notes: multiple overlapping ownership domains exist (`tee_device`, `tee_context`, `tee_shm`), and comments explicitly warn about unregistration vs. lingering contexts; shared-memory kind is encoded by flags, so helpers like `tee_shm_is_dynamic()` are part of correctness, not just convenience.

## `sources/bpf-next/include/linux/tee_drv.h`
- Purpose: TEE subsystem API exposed to TEE client drivers and generic callers.
- Important symbols: `struct tee_context`, `tee_shm`, `tee_param` and its unioned subtypes, shm allocation/registration/query APIs, client context/session/invoke/cancel APIs, `struct tee_client_device`, `tee_client_driver`, registration helpers/macros.
- Dependencies: driver core, kref/refcount, mod_devicetable, public `tee.h`.
- Integration role: client drivers use this layer to locate a TEE, open contexts/sessions, pass parameters/shared memory, and bind tee-backed devices on `tee_bus_type`.
- Risks/study notes: `tee_context.releasing` exists specifically to break circular dependencies during shm release, signaling nontrivial lifetime rules; `tee_param` is a tagged union driven by `attr`, so type mismatches are a common study target.

## `sources/bpf-next/include/linux/tegra-icc.h`
- Purpose: Tegra interconnect client type and BPMP client-ID definitions.
- Important symbols: `enum tegra_icc_client_type`; a long list of `TEGRA_ICC_BPMP_*` numeric IDs.
- Dependencies: none beyond standard preprocessing.
- Integration role: shared numeric contract between Tegra interconnect consumers and BPMP-facing code.
- Risks/study notes: this is effectively an ID registry; correctness depends on exact numeric stability, especially if firmware and kernel must agree.

## `sources/bpf-next/include/linux/tegra-mipi-cal.h`
- Purpose: provider/consumer API for Tegra MIPI calibration hardware.
- Important symbols: `struct tegra_mipi_device`, `struct tegra_mipi_ops`, provider registration `devm_tegra_mipi_add_provider()`, consumer acquisition and operation wrappers `tegra_mipi_request/free/enable/disable/start_calibration/finish_calibration`.
- Dependencies: platform device/device-tree types are referenced but not included here, implying inclusion ordering requirements elsewhere.
- Integration role: calibration controller drivers register an ops table; client drivers request a MIPI calibration device by DT node and drive a small enable/calibrate/finish lifecycle.
- Risks/study notes: the header only declares wrappers, so study should confirm whether wrappers validate `ops` and balance enable/disable properly; missing direct includes for referenced structs means compile users must already pull the right platform/OF headers.

## `sources/bpf-next/include/linux/termios_internal.h`
- Purpose: internal termios/termio conversion declarations and default control-character initializer.
- Important symbols: `INIT_C_CC` and optional `INIT_C_CC_VDSUSP_EXTRA`; converters between user `termio`/`termios`/`termios2` and kernel `ktermios`.
- Dependencies: `uaccess` and architecture termios definitions from `asm/termios.h`; interface shape depends on `TCGETS2`.
- Integration role: TTY core and drivers use these helpers when servicing legacy and modern ioctl formats.
- Risks/study notes: the public surface changes with `TCGETS2`, so callers must match the architecture’s termios ABI; `INIT_C_CC` encodes classic Unix defaults and optional `VDSUSP` support.

## `sources/bpf-next/include/linux/text-patching.h`
- Purpose: generic wrapper for architecture text-patching support with a fallback byte-copy implementation.
- Important symbols: `text_poke_copy()`.
- Dependencies: architecture header `asm/text-patching.h`; fallback uses `memcpy`.
- Integration role: lets architecture code override text patching copy semantics while giving common code a default symbol if none exists.
- Risks/study notes: fallback is only a raw copy, so any arch requiring cache/TLB/instruction-synchronization semantics must override it in `asm/text-patching.h`.

## `sources/bpf-next/include/linux/textsearch.h`
- Purpose: generic pluggable text-search framework.
- Important symbols: flags `TS_AUTOLOAD`, `TS_IGNORECASE`; state/config/ops structs `ts_state`, `ts_ops`, `ts_config`; inline search helpers `textsearch_find()`, `textsearch_next()`, pattern accessors; allocator `alloc_ts_config()`, private-area accessor `ts_config_priv()`.
- Dependencies: kernel lists, module ownership, slab allocation, error pointers.
- Integration role: search algorithms register via `textsearch_register()`, and users prepare a config by algorithm name and search via callbacks that feed block-oriented data.
- Risks/study notes: block-search API depends on correct `get_next_block()`/`finish()` behavior and state persistence in `state->cb`; `textsearch_next()` always calls `finish()` after each `find`, so algorithm/users must expect that lifecycle.

## `sources/bpf-next/include/linux/textsearch_fsm.h`
- Purpose: token definitions for a finite-state-machine flavored text-search/pattern engine.
- Important symbols: token type enums `TS_FSM_*`, recurrence enums `TS_FSM_SINGLE/PERHAPS/ANY/MULTI/HEAD_IGNORE`, `struct ts_fsm_token`.
- Dependencies: only integer types.
- Integration role: provides compact token encoding likely consumed by an FSM-based textsearch implementation.
- Risks/study notes: this file is purely declarative; the recurrence/type enums are effectively ABI within the in-kernel matcher implementation, so parser and executor must stay aligned.

## `sources/bpf-next/include/linux/thermal.h`
- Purpose: main thermal framework interface for thermal zones, trips, cooling devices, notifications, and OF helpers.
- Important symbols: constants like `THERMAL_TEMP_INVALID`, `THERMAL_NO_LIMIT`; enums `thermal_trend`, `thermal_notify_event`; structs `thermal_trip`, `cooling_spec`, `thermal_zone_device_ops`, `thermal_cooling_device_ops`, `thermal_cooling_device`, `thermal_zone_params`; registration/update/query APIs for zones and cooling devices.
- Dependencies: OF, IDR, device model, sysfs, workqueues, UAPI thermal definitions; behavior varies with `CONFIG_THERMAL` and `CONFIG_THERMAL_OF`.
- Integration role: platform thermal drivers register zones/trips and callbacks; cooling-device drivers register throttling actuators; framework binds them and surfaces state to sysfs/hwmon/userspace.
- Risks/study notes: many helpers degrade to `ERR_PTR(-ENODEV)` or no-ops when thermal support is disabled; `struct thermal_trip` includes writable-flag bits that matter for sysfs mutability; study should track zone/device locking and binding semantics in implementation files.

## `sources/bpf-next/include/linux/thread_info.h`
- Purpose: common low-level thread flag/syscall-work accessors and miscellaneous thread-info helpers.
- Important symbols: `current_thread_info()`, syscall-work bit enum and masks under `CONFIG_GENERIC_ENTRY`, restart helper `set_restart_fn()`, thread-flag set/test/clear wrappers, `read_ti_thread_flags()`, `tif_need_resched()`, fallback definitions for `TIF_NEED_RESCHED_LAZY` and `TIF_RSEQ`.
- Dependencies: architecture `asm/thread_info.h`/`asm/current.h`, bitops, restart blocks, task/thread_info layout.
- Integration role: entry/exit code, signal/restart logic, and scheduling paths manipulate per-thread low-level flags through these wrappers.
- Risks/study notes: behavior changes significantly between `CONFIG_GENERIC_ENTRY` and legacy TIF-based syscall work; some helpers are marked `__always_inline` and intended for `noinstr` contexts, so instrumentation assumptions matter.

## `sources/bpf-next/include/linux/threads.h`
- Purpose: system-wide thread/pid count limits and CPU-count constants.
- Important symbols: `NR_CPUS`, `MIN_THREADS_LEFT_FOR_ROOT`, `PID_MAX_DEFAULT`, `PID_MAX_LIMIT`, `PIDS_PER_CPU_DEFAULT`, `PIDS_PER_CPU_MIN`.
- Dependencies: config options like `CONFIG_NR_CPUS` and `CONFIG_BASE_SMALL`, `PAGE_SIZE`, word size.
- Integration role: shared tunable defaults for pid/thread allocation and static CPU bitmap sizing.
- Risks/study notes: `NR_CPUS` is explicitly for static sizing, not runtime CPU count; pid limits vary with architecture word size and tiny/base-small builds.

## `sources/bpf-next/include/linux/thunderbolt.h`
- Purpose: large internal Thunderbolt/USB4 service API covering domains, XDomain properties/services, protocol handlers, NHI rings, and service-driver interfaces.
- Important symbols: config package types, `enum tb_security_level`, core objects `struct tb`, `tb_xdomain`, `tb_service`, `tb_nhi`, `tb_ring`, property tree structs `tb_property_dir`/`tb_property`, service-driver structs, ring/frame APIs, xdomain path/hopid helpers.
- Configuration/dependencies: almost everything is under `IS_REACHABLE(CONFIG_USB4)`; depends on device core, PCI, UUIDs, IDA/IDR, workqueues, DMA, debugfs, protocol property serialization.
- Integration role: provides the object model for a Thunderbolt domain, remote-domain discovery/properties, service enumeration/binding, protocol-handler dispatch, and host-interface DMA ring management.
- Risks/study notes: this header mixes control-plane objects, wire-format/property abstractions, and DMA rings, so lifetime/locking boundaries are critical; many helpers assume locks (`tb->lock`, `xd->lock`, ring locks) or device refcount discipline; ring descriptor flags reuse bit values for TX/RX meanings, so context matters.

## `sources/bpf-next/include/linux/ti-emif-sram.h`
- Purpose: TI AM33xx EMIF suspend/resume SRAM support structures and assembly-offset generation.
- Important symbols: `struct emif_regs_amx3`, `ti_emif_pm_data`, `ti_emif_pm_functions`, `ti_emif_asm_offsets()`, APIs `ti_emif_copy_pm_function_table()` and `ti_emif_get_mem_type()`.
- Dependencies: `kbuild.h` for `DEFINE/BLANK`, packed/aligned layout, genalloc pool.
- Integration role: captures EMIF register state and function-pointer offsets in a form consumable by SRAM-resident low-level power-management code and generated assembly constants.
- Risks/study notes: packed/aligned structs and emitted offsets are ABI-like contracts with assembly/SRAM blobs; any field reordering changes generated constants and suspend/resume behavior.

## `sources/bpf-next/include/linux/ti_wilink_st.h`
- Purpose: shared transport API and internal data structures for TI WiLink combo chips sharing one serial interface across BT/FM/GPS and low-level power management.
- Important symbols: `enum proto_type`, `struct st_proto_s`, registration APIs `st_register()/st_unregister()`, transport/core state struct `st_data_s`, KIM structs and helpers, LL PM constants/states, BTS firmware-script structs, platform data `ti_st_plat_data`.
- Dependencies: skbuffs, tty, workqueues, firmware loading, platform devices, power management message types.
- Integration role: protocol drivers register channel parsers/writers with the shared transport core; KIM handles line-discipline setup and firmware download; LL code manages sleep/wakeup handshakes over the UART.
- Risks/study notes: header exposes many internal state machines (`st_state`, RX/TX states, LL sleep states), suggesting tight coupling across modules; packed BTS/HCI structs are wire/script-format sensitive; comments show significant asynchronous behavior around firmware download and PM.

## `sources/bpf-next/include/linux/tick.h`
- Purpose: global tick/nohz/broadcast timer control interface.
- Important symbols: init/suspend/resume hooks, broadcast mode/state enums and helpers, nohz dependency bits/masks, `tick_nohz_*` APIs, `tick_dep_*` wrappers, `tick_nohz_full_cpu()` logic.
- Dependencies: clockevents, irq/context tracking, per-cpu masks, RCU, static keys, sched/task structures; feature surface varies heavily with `CONFIG_GENERIC_CLOCKEVENTS`, `CONFIG_NO_HZ_COMMON`, `CONFIG_NO_HZ_FULL`, hotplug, suspend.
- Integration role: scheduler, idle loop, RCU, perf, and timekeeping code use this header to stop/restart ticks, manage broadcast timers, and declare dependencies that force periodic ticks on full-dynticks CPUs.
- Risks/study notes: many wrappers optimize away via static keys/config guards, so semantic behavior changes drastically by config; dependency APIs are intentionally cheap in off-cases, meaning missed full-nohz checks are a common integration hazard.

## `sources/bpf-next/include/linux/tifm.h`
- Purpose: TI FlashMedia host/socket/driver interface with register definitions.
- Important symbols: host/socket register offsets, bit masks (`TIFM_CTRL_*`, `TIFM_FIFO_*`, `TIFM_DMA_*`), card types, structs `tifm_dev`, `tifm_driver`, `tifm_adapter`, and allocation/registration/DMA mapping helpers.
- Dependencies: PCI, workqueues, spinlocks, scatterlists, device model.
- Integration role: host controller drivers allocate `tifm_adapter`/`tifm_dev` objects and media drivers bind via `tifm_driver` to sockets representing specific card types.
- Risks/study notes: MMIO register constants are the hardware contract; adapter/socket structs expose callbacks for card/data events and media switching, so concurrency around interrupt/work paths is important.

## `sources/bpf-next/include/linux/timb_dma.h`
- Purpose: platform-data schema for the Timberdale FPGA DMA engine.
- Important symbols: `struct timb_dma_platform_data_channel`, `struct timb_dma_platform_data`.
- Dependencies: uses `bool` and standard integer types.
- Integration role: board/platform code describes DMA channel directions and descriptor sizing to the DMA driver.
- Risks/study notes: channel array is fixed at 32 entries; correctness depends on platform data matching actual FPGA design, especially descriptor counts/elements.

## `sources/bpf-next/include/linux/timb_gpio.h`
- Purpose: platform-data schema for the Timberdale GPIO driver.
- Important symbols: `struct timbgpio_platform_data` with `gpio_base`, `nr_pins`, `irq_base`.
- Dependencies: none beyond basic types.
- Integration role: board code passes numbering and IRQ capability information to the GPIO driver.
- Risks/study notes: negative sentinel values (`-1`) have semantic meaning for dynamic allocation and no-IRQ support; `nr_pins` is expected to be 1-32 by comment, but not enforced here.

## `sources/bpf-next/include/linux/time.h`
- Purpose: common kernel time helpers bridging user copy, `timespec64`, legacy time32, and calendar conversion.
- Important symbols: `sys_tz`, `get_/put_timespec64`, `get_/put_itimerspec64`, `mktime64`, `do_utimes`, `struct tm`, `time64_to_tm`, `itimerspec64_valid()`, 32-bit relative-time macros `time_after32`, `time_before32`, `time_between32`.
- Dependencies: cache/math helpers, `time64.h`, legacy `time32.h`, vdso time helpers, POSIX timers config.
- Integration role: shared conversion/validation layer for syscalls, filesystem timestamp setting, and clock/calendar math.
- Risks/study notes: this header still carries legacy `struct timezone` and time32 compatibility interfaces; the 32-bit comparison macros are only safe for relative times within the documented wrap window.

## `sources/bpf-next/include/linux/time32.h`
- Purpose: legacy 32-bit time compatibility definitions for pre-time64 interfaces.
- Important symbols: `struct old_itimerspec32`, `old_utimbuf32`, `old_timex32`, converters `get_/put_old_timespec32`, `get_/put_old_itimerspec32`, `get_/put_old_timex32`, `ns_to_kernel_old_timeval()`.
- Dependencies: `time64.h`, `timex.h`, VDSO 32-bit time types.
- Integration role: compatibility syscall paths and old on-disk/wire/kernel ABIs use these types and conversion helpers.
- Risks/study notes: header explicitly marks these interfaces as transitional/2038-problematic; struct layouts are ABI-sensitive and should not be “cleaned up.”

## `sources/bpf-next/include/linux/time64.h`
- Purpose: core 64-bit kernel time types, limits, validation, arithmetic, and conversions.
- Important symbols: `time64_t`, `timespec64`, `itimerspec64`, bounds `TIME64_MAX/MIN`, `KTIME_MAX/MIN`, `TIME_SETTOD_SEC_MAX`; helpers `timespec64_equal/compare/add/sub/valid*`, `timespec64_to_ns()`, `timespec64_add_ns()`, extern normalization/conversion functions.
- Dependencies: math helpers, VDSO time64 definitions, UAPI time constants.
- Integration role: foundational type layer for nearly all modern kernel timekeeping and syscall timestamp handling.
- Risks/study notes: validation helpers intentionally separate “syntactically valid,” “ktime-safe,” and “settimeofday-safe”; saturation behavior in `timespec64_to_ns()` prevents overflow but can hide extreme inputs if callers expect strict failure.

## `sources/bpf-next/include/linux/time_namespace.h`
- Purpose: time namespace object model and offset-application helpers.
- Important symbols: `struct timens_offsets`, `struct time_namespace`, globals `init_time_ns`/`init_user_ns`, lifecycle APIs `copy_time_ns()`, `free_time_ns()`, `timens_on_fork()`, proc offset APIs, inline offset helpers for monotonic/boottime and `timens_ktime_to_host()`, VDSO hooks `timens_commit()`/`find_timens_vvar_page()`.
- Dependencies: sched/nsproxy/ns_common/user namespaces, `timespec64`, cleanup helpers, optional VDSO page support.
- Integration role: per-namespace clock offsets are attached via `nsproxy`; readers and proc controls use these helpers to translate between namespace-visible and host times.
- Risks/study notes: `frozen_offsets` documents an important one-way state transition once tasks join; disabled-config behavior rejects `CLONE_NEWTIME` with `-EINVAL` while otherwise passing through old namespaces.

## `sources/bpf-next/include/linux/timecounter.h`
- Purpose: generic cyclecounter-to-nanoseconds accumulation layer for hardware counters that may wrap.
- Important symbols: `CYCLECOUNTER_MASK()`, `struct cyclecounter`, `struct timecounter`, helpers `cyclecounter_cyc2ns()`, `timecounter_adjtime()`, `timecounter_cyc2time()`, and extern `timecounter_init()`/`timecounter_read()`.
- Dependencies: integer types only.
- Integration role: PTP/network/timestamping code can wrap a free-running device counter and get monotonic nanosecond values plus historical cycle-to-time conversion.
- Risks/study notes: users must poll often enough that the underlying cycle counter does not wrap more than once between reads; `timecounter_cyc2time()` only guarantees correctness within half the counter range.

## `sources/bpf-next/include/linux/timekeeper_internal.h`
- Purpose: internal-only timekeeper state definitions used by core timekeeping and VDSO update code.
- Important symbols: `enum timekeeper_ids`, `struct tk_read_base`, `struct timekeeper`, VDSO update hooks `update_vsyscall()`, `vdso_time_update_aux()`.
- Dependencies: clocksource, jiffies, time types, optional POSIX aux clocks and generic time-vsyscall config.
- Integration role: encapsulates both fast-read bases and slower update-state for realtime/monotonic/raw/boottime/TAI/AUX clocks.
- Risks/study notes: comments document cacheline layout and intended hot-path access patterns, so struct layout is performance-critical; this is not a stable external interface and the header explicitly warns against casual inclusion.

## `sources/bpf-next/include/linux/timekeeping.h`
- Purpose: public kernel timekeeping API for getting current time in multiple domains/formats and for some settime/crosstimestamp operations.
- Important symbols: `ktime_get*`, `ktime_get_real*`, `ktime_get_boottime*`, `ktime_get_clocktai*`, raw/coarse/fast variants, `do_settimeofday64()`, auxiliary clock helpers, `struct system_time_snapshot`, `system_device_crosststamp`, `system_counterval_t`, crosstimestamp and persistent-clock APIs.
- Dependencies: errno, clocksource IDs, `ktime.h`, POSIX aux clock config.
- Integration role: canonical access layer used throughout the kernel by schedulers, filesystems, networking, drivers, and timestamping code.
- Risks/study notes: many inline helpers are thin wrappers over a small core set of functions; callers must choose the correct clock domain carefully because suspend inclusion, NTP adjustments, and wall-clock semantics differ.

## `sources/bpf-next/include/linux/timer.h`
- Purpose: core low-resolution timer API, initialization macros, flags, and lifecycle functions.
- Important symbols: timer flags `TIMER_DEFERRABLE`, `TIMER_PINNED`, `TIMER_IRQSAFE`; initializers `DEFINE_TIMER`, `timer_setup()`, `timer_setup_on_stack()`; query `timer_pending()`; queue/control APIs `add_timer*`, `mod_timer*`, `timer_delete*`, `timer_shutdown*`; jiffies rounding helpers.
- Dependencies: `ktime`, debugobjects, lockdep, `timer_types.h`, hrtimer linkage for `it_real_fn`.
- Integration role: standard infrastructure for deferred callbacks scheduled by jiffies-based expiration on per-CPU timer wheels.
- Risks/study notes: comments explicitly warn that `TIMER_IRQSAFE` is special-case infrastructure, not a general execution model; initialization must respect on-stack debugobject rules; delete vs shutdown semantics are separate and worth following in implementation.

## `sources/bpf-next/include/linux/timer_types.h`
- Purpose: concrete `struct timer_list` definition separated from higher-level timer APIs.
- Important symbols: `struct timer_list` fields `entry`, `expires`, `function`, `flags`, optional `lockdep_map`.
- Dependencies: lockdep types, hlist node, basic integer types.
- Integration role: shared type included where only timer storage/layout is needed without all of `timer.h`.
- Risks/study notes: runtime-mutating fields are deliberately grouped for cache locality; direct field poking outside timer core should be treated cautiously because APIs in `timer.h` own most semantics.

## `sources/bpf-next/include/linux/timerfd.h`
- Purpose: internal convenience macros for valid `timerfd` flag sets.
- Important symbols: `TFD_SHARED_FCNTL_FLAGS`, `TFD_CREATE_FLAGS`, `TFD_SETTIME_FLAGS`.
- Dependencies: UAPI `linux/timerfd.h`.
- Integration role: syscall/anoninode implementation can validate allowed user flags against these masks.
- Risks/study notes: this file is tiny but ABI-relevant because accepted flag bits define syscall behavior.

## `sources/bpf-next/include/linux/timeriomem-rng.h`
- Purpose: platform-data/config struct for timer-IO-memory backed RNG devices.
- Important symbols: `struct timeriomem_rng_data` with MMIO `address`, sampling `period`, entropy `quality`.
- Dependencies: requires `__iomem` annotations from inclusion context.
- Integration role: board/driver glue describes how often to sample an MMIO timer source and how much entropy to credit.
- Risks/study notes: `quality` is entropy-per-1024-bits, so misconfiguration directly affects kernel RNG accounting.

## `sources/bpf-next/include/linux/timerqueue.h`
- Purpose: timerqueue API built on rbtrees, including cached and linked-node variants.
- Important symbols: add/del/iterate declarations; inlines `timerqueue_getnext()`, `timerqueue_init()`, `timerqueue_node_queued()`, head initializers; linked variants `timerqueue_linked_*`.
- Dependencies: rbtree core and `timerqueue_types.h`.
- Integration role: used by subsystems needing sorted timer/deadline queues without the full timer wheel.
- Risks/study notes: queue membership is encoded via RB node emptiness, so callers must initialize nodes correctly; linked-node helpers depend on specialized linked-rbtree behavior.

## `sources/bpf-next/include/linux/timerqueue_types.h`
- Purpose: bare type definitions for timerqueue nodes and heads.
- Important symbols: `struct timerqueue_node`, `timerqueue_head`, `timerqueue_linked_node`, `timerqueue_linked_head`.
- Dependencies: rbtree types and `ktime_t`.
- Integration role: minimal include for code that stores timerqueue objects or embeds them in other structs.
- Risks/study notes: like `timer_types.h`, semantics live elsewhere; `expires` is the sort key and must stay consistent with queue operations.

## `sources/bpf-next/include/linux/timex.h`
- Purpose: kernel NTP/adjtimex tuning constants, entropy-source fallback, and adjtimex APIs.
- Important symbols: mode bits `ADJ_ADJTIME`, `ADJ_OFFSET_*`; entropy macro `random_get_entropy()`; PLL/FLL constants `SHIFT_PLL`, `SHIFT_FLL`, `MAXTC`, `MAXPHASE`, `MAXFREQ`; helpers/macros `shift_right`, `NTP_INTERVAL_*`; APIs `do_adjtimex()`, `do_clock_adjtime()`, `hardpps()`, `read_current_timer()`.
- Dependencies: UAPI timex, arch `asm/timex.h`, timing constants from `param.h`, compiler/types.
- Integration role: time discipline code, PPS handling, adjtimex syscalls, and `/dev/random` entropy collection use this contract.
- Risks/study notes: many numeric constants are algorithm-tuning parameters documented in comments, not arbitrary defines; `random_get_entropy()` must stay extremely cheap and arch overrides are expected where possible.

## `sources/bpf-next/include/linux/tnum.h`
- Purpose: tracked-number abstract domain API used to model partially-known bit patterns.
- Important symbols: `struct tnum { value, mask; }`, constructors `tnum_const`, `tnum_unknown`, `tnum_range`, arithmetic/bitwise transforms, set relations `tnum_overlap`, `tnum_intersect`, `tnum_union`, alignment/subset helpers, formatting functions, subregister helpers, `tnum_step()`.
- Dependencies: integer types only.
- Integration role: verifier-style analyses can propagate uncertainty through arithmetic while retaining bit-level facts.
- Risks/study notes: comments warn that `tnum_range()` can overapproximate significantly; that matters when using `tnum_in()` or reasoning about tight numeric bounds. This is an abstract interpretation interface, so precision tradeoffs are deliberate.

## `sources/bpf-next/include/linux/topology.h`
- Purpose: generic CPU/NUMA topology accessors, defaults, and iteration helpers layered over arch topology.
- Important symbols: distance constants/macros, NUMA node/cpu accessors (`numa_node_id`, `cpu_to_node`, `numa_mem_id`, `cpu_to_mem`), topology IDs and cpumask defaults, `topology_is_primary_thread()`, NUMA iteration macros `for_each_node_numadist` and `for_each_numa_hop_mask`, per-CPU `cpu_scale`.
- Dependencies: arch topology, cpumask/nodemask, MM zone, SMP, percpu, optional NUMA and memoryless-node configs.
- Integration role: scheduler, NUMA balancing, sysfs topology export, and capacity-aware code query topology via these helpers while architecture code overrides specifics.
- Risks/study notes: this file relies heavily on fallback macros, so behavior on an architecture may be much more trivial than on others; some iterators require RCU and are O(N^2), as documented.

## `sources/bpf-next/include/linux/torture.h`
- Purpose: shared utilities for in-kernel torture-test modules.
- Important symbols: parameter/logging macros (`torture_param`, `TOROUT_*`), CPU online/offline exerciser APIs, `torture_random_state` and RNG helpers, high-resolution sleep helpers, shuffle/stutter/shutdown helpers, init/cleanup lifecycle, kthread creation/stopping wrappers, optional `torture_sched_setaffinity()`.
- Dependencies: threads/cpumasks/spinlocks/completions/debugobjects/hrtimers and various config checks.
- Integration role: RCU/lock torture and similar modules use this as a common harness for randomized delays, CPU hotplug stress, logging, and worker-thread management.
- Risks/study notes: many helpers are test-framework specific and assume module/global state such as `torture_type` and `verbose`; output macros intentionally sleep in verbose mode, which matters if reused in latency-sensitive test paths.

## `sources/bpf-next/include/linux/toshiba.h`
- Purpose: tiny internal wrapper for Toshiba SMM access.
- Important symbols: `tosh_smm(SMMRegisters *regs)`.
- Dependencies: UAPI `linux/toshiba.h` for `SMMRegisters`.
- Integration role: Toshiba platform driver code can issue SMM calls through a single declared entry point.
- Risks/study notes: the ABI surface is almost entirely the `SMMRegisters` struct from UAPI; correctness depends on exact register layout and calling convention, not on logic in this header.
