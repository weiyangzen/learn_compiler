## `sources/bpf-next/kernel/power/hibernate.c`
- Purpose: top-level suspend-to-disk orchestration. It owns hibernation policy, platform hooks, resume-device discovery, `/sys/power/*` hibernation knobs, and the main `hibernate()` / `software_resume()` flows.
- Important symbols: `hibernation_mode`, `hibernation_ops`, `hibernate_acquire()/hibernate_release()`, `hibernation_available()`, `hibernate()`, `hibernation_snapshot()`, `hibernation_restore()`, `hibernate_quiet_exec()`, `software_resume_initcall()`, `hib_comp_algo`, `hibernate_compressor`.
- Configuration and interfaces: boot params `resume=`, `resume_offset=`, `hibernate=`, `noresume`, `resumewait`, `resumedelay=`, `nohibernate`; sysfs attrs `disk`, `resume`, `resume_offset`, `image_size`, `reserved_size`; module param `compressor`.
- Dependencies: heavily integrates with device PM (`dpm_*`), process freezing, console control, CPU hotplug/idle helpers, syscore suspend, swap/image helpers from `snapshot.c` and `swap.c`, and crypto acomp availability checks.
- Integration role: bridges policy and mechanism. It chooses platform vs shutdown/reboot/suspend/test-resume behavior, calls snapshot creation/loading, writes image flags consumed by `swap.c`, and exposes operational state to the rest of PM.
- Risks and study notes: many paths rely on strict sequencing and lock discipline around `system_transition_mutex`; `in_suspend` drives bifurcated control flow after low-level restore; compressor support is validated both on save and on resume; availability is blocked by lockdown, secretmem, and CXL memory activity.

## `sources/bpf-next/kernel/power/main.c`
- Purpose: PM core glue for common sleep infrastructure, especially `/sys/power` setup, notifier chains, fs-sync helpers, suspend statistics, and shared transition helpers.
- Important symbols: `pm_restrict_gfp_mask()/pm_restore_gfp_mask()`, `lock_system_sleep()/unlock_system_sleep()`, `pm_sleep_fs_sync()`, `register_pm_notifier()`, `power_kobj`, `pm_async_enabled`, `filesystem_freeze_enabled`, `state_store()`, `wakeup_count`, `autosleep`, `suspend_stats`.
- Configuration and interfaces: boot params `pm_async=` and `pm_debug_messages`; sysfs attributes for `state`, `pm_async`, `wakeup_count`, `mem_sleep`, `sync_on_suspend`, `autosleep`, wake locks, PM test/debug flags, freeze timeout, and filesystem freezing; debugfs `suspend_stats`.
- Dependencies: consumes suspend/hibernate entry points from other power files, autosleep and wakeup-source APIs, ACPI for low-power S0 gating of some stats, workqueues for async fs sync, and notifier infrastructure.
- Integration role: central userspace control surface under `/sys/power` and shared runtime services used by both suspend and hibernate paths.
- Risks and study notes: `saved_gfp_count` makes GFP-mask restriction nestable but requires the transition mutex; `pm_sleep_fs_sync()` intentionally aborts on wakeup events; visibility of some statistics depends on ACPI state; `state_store()` routes `"disk"` directly into `hibernate()`.

## `sources/bpf-next/kernel/power/power.h`
- Purpose: internal header for the power-management subsystem. It defines shared structs, flags, macros, and cross-file declarations for suspend, hibernate, snapshot, swap, autosleep, wakelocks, and test support.
- Important symbols: `struct swsusp_info`, `struct snapshot_handle`, image flags `SF_*`, `power_attr`/`power_attr_ro`, `image_size`, `reserved_size`, `in_suspend`, `swsusp_resume_device`, `hib_comp_algo`, `pm_test_level`, `pm_sleep_disable_secondary_cpus()/enable_secondary_cpus()`.
- Configuration role: extensive `#ifdef` shaping. Behavior and available APIs depend on `CONFIG_HIBERNATION`, `CONFIG_SUSPEND`, `CONFIG_PM_SLEEP`, `CONFIG_PM_AUTOSLEEP`, `CONFIG_PM_WAKELOCKS`, `CONFIG_HIGHMEM`, `CONFIG_STRICT_KERNEL_RWX`, and arch hibernation header support.
- Dependencies: wraps external kernel PM/CPU/freezer/crypto types and exports internal contracts between `hibernate.c`, `snapshot.c`, `swap.c`, `suspend.c`, `main.c`, and `user.c`.
- Integration role: the ABI between power subsystem translation units. In particular, `SF_PLATFORM_MODE`, `SF_NOCOMPRESS_MODE`, `SF_CRC32_MODE`, and `SF_COMPRESSION_ALG_LZ4` are the on-disk image protocol used across save/resume.
- Risks and study notes: the comment on `SF_COMPRESSION_ALG_LZO` marks it as a dummy default bit convention rather than a real bit; many APIs devolve to stubs under disabled configs, so call sites rely on compile-time feature selection.

## `sources/bpf-next/kernel/power/poweroff.c`
- Purpose: registers SysRq `o` handling to power off the machine cleanly through the normal reboot API.
- Important symbols: `handle_poweroff()`, `poweroff_work`, `sysrq_poweroff_op`, `pm_sysrq_init()`.
- Dependencies: sysrq registration, workqueue scheduling, `kernel_power_off()`, and CPU mask helpers.
- Integration role: tiny operational hook that funnels emergency/manual poweroff into the PM/reboot stack instead of doing inline hard shutdown from the SysRq context.
- Risks and study notes: it always schedules work on the first online CPU, so behavior depends on boot CPU availability semantics; there is no extra policy gating here beyond SysRq enable masks.

## `sources/bpf-next/kernel/power/process.c`
- Purpose: freezer implementation for PM transitions. It freezes/thaws userspace, kernel threads, and freezable workqueues around suspend/hibernate.
- Important symbols: `freeze_timeout_msecs`, `try_to_freeze_tasks()`, `freeze_processes()`, `freeze_kernel_threads()`, `thaw_processes()`, `thaw_kernel_threads()`.
- Dependencies: freezer core, OOM killer control, workqueue freezer hooks, task iteration via `for_each_process_thread`, wakeup-event checks, and suspend tracepoints.
- Integration role: shared prerequisite layer for both suspend and hibernate paths. `freeze_processes()` also disables usermode helpers and OOM killer interactions to stabilize system state before device freeze.
- Risks and study notes: failure paths are asymmetric by design: kernel-thread freeze failure thaws only kernel threads, leaving caller responsible for userspace thaw; abort-on-wakeup is built into the retry loop; diagnostics dump still-freezing tasks and workqueues, which is crucial when freeze hangs.

## `sources/bpf-next/kernel/power/qos.c`
- Purpose: implementation of PM QoS aggregation and public APIs for latency/frequency constraints, including userspace misc devices for CPU latency constraints.
- Important symbols: `pm_qos_update_target()`, `pm_qos_update_flags()`, `cpu_latency_qos_*`, `cpu_wakeup_latency_qos_*`, `freq_constraints_init()`, `freq_qos_add/update/remove_request()`, notifier registration helpers.
- Dependencies: global `pm_qos_lock`, plist-based priority aggregation, blocking notifiers, miscdevice/file operations, tracepoints, and CPU idle wakeup hooks.
- Integration role: provides system-wide and subsystem-facing constraint propagation. CPU latency requests can wake idle CPUs when the effective target tightens; frequency QoS exposes a reusable constraint container for other subsystems.
- Configuration and interfaces: CPU-latency misc device `cpu_dma_latency`; optional `cpu_wakeup_latency`; CPU-latency code is gated by `CONFIG_CPU_IDLE`, wakeup-latency device by `CONFIG_PM_QOS_CPU_SYSTEM_WAKEUP`.
- Risks and study notes: constraint type semantics matter (`PM_QOS_MIN` vs `PM_QOS_MAX` invert aggregation direction); request objects must not be reused incorrectly because active-state checks are shallow; flags QoS recomputes ORed state by linear scan on removal.

## `sources/bpf-next/kernel/power/snapshot.c`
- Purpose: core in-memory snapshot engine for hibernation. It builds memory bitmaps, decides which pages are saveable, allocates copy storage, serializes/deserializes image contents, and manages restore-time page safety.
- Important symbols: `reserved_size`, `image_size`, `create_basic_memory_bitmaps()`, `hibernate_preallocate_memory()`, `swsusp_save()`, `snapshot_read_next()`, `snapshot_write_next()`, `snapshot_write_finalize()`, `restore_highmem()`, `register_nosave_region()`.
- Dependencies: MM/page allocator internals, zone iteration, highmem handling, direct-map/pagealloc helpers, strict-RWX page protection, architecture header hooks, and the bitmap/page-state contract shared with `swap.c` and `hibernate.c`.
- Integration role: this is the hibernation image format producer/consumer in RAM. `swap.c` streams pages through `snapshot_*`; `hibernate.c` manages transition sequencing around it.
- Risks and study notes: safety depends on the forbidden/free bitmap discipline and “safe page” allocation strategy during restore; control flow distinguishes zero pages, metadata pages, copied pages, and highmem conflict PBEs; restore-time write-protect support is optional and architecture/config dependent; bitmap and allocator logic is dense and central to correctness.

## `sources/bpf-next/kernel/power/suspend.c`
- Purpose: suspend-to-RAM / standby / s2idle orchestration, including platform callbacks, state exposure, debug test stages, and the main `pm_suspend()` path.
- Important symbols: `pm_states`, `mem_sleep_states`, `mem_sleep_current`, `suspend_set_ops()`, `s2idle_set_ops()`, `suspend_devices_and_enter()`, `pm_suspend()`, `enter_state()`, `suspend_prepare()`, `suspend_enter()`.
- Configuration and interfaces: boot param `mem_sleep_default=`; uses `/sys/power/state` and `/sys/power/mem_sleep` wiring from `main.c`; `CONFIG_PM_DEBUG` adds staged test sleeps.
- Dependencies: platform suspend ops, optional s2idle ops, notifier chain, process freezer, fs sync/freezing, device PM (`dpm_*`), syscore suspend, wakeup detection, and CPU idle/hotplug helpers.
- Integration role: the non-hibernation half of system sleep. It provides the generic transition skeleton reused by sysfs entry points and by `user.c`’s `SNAPSHOT_S2RAM`.
- Risks and study notes: `PM_SUSPEND_MEM` is translated to `mem_sleep_current`; s2idle and platform suspend have different callback families and wakeup rules; repeated suspend attempts can occur via `platform_suspend_again()`; lock ordering centers on `system_transition_mutex`.

## `sources/bpf-next/kernel/power/suspend_test.c`
- Purpose: boot-time suspend self-test using RTC wake alarms, mainly for sanity-checking supported suspend states.
- Important symbols: `suspend_test_start()`, `suspend_test_finish()`, `setup_test_suspend()`, `test_wakealarm()`, `test_suspend()`, `test_repeat_count_max/current`.
- Configuration and interfaces: boot param `test_suspend=<state>[,N]`; states are matched against `pm_labels`; runs as `late_initcall`.
- Dependencies: RTC class/device APIs, `pm_suspend()`, jiffies-based timing, and PM state labels exposed by `suspend.c`.
- Integration role: optional validation harness layered on top of the normal suspend path, not a separate mechanism.
- Risks and study notes: timing uses jiffies and warns if a phase exceeds 10 seconds, which is intentionally crude; fallback order is `mem -> standby -> s2idle` if earlier states fail; it only works if a wakealarm-capable RTC with wakeup support is available.

## `sources/bpf-next/kernel/power/swap.c`
- Purpose: persistent storage backend for hibernation images on swap, including swap-map management, signature/header handling, async BIO I/O, compression/decompression, and CRC32 validation.
- Important symbols: `struct swsusp_header`, `alloc_swapdev_block()`, `free_all_swap_pages()`, `swsusp_write()`, `swsusp_read()`, `swsusp_check()`, `swsusp_unmark()`, `swsusp_header_flags`, `hibernate_compression_threads`, `hib_comp_algo`.
- Dependencies: block layer/BIOs, swap allocator APIs, `snapshot_read_next()` / `snapshot_write_next()`, async crypto acomp, kernel threads, CRC32, and `power_kobj` for sysfs registration.
- Configuration and interfaces: image flags encode platform mode, compression mode, CRC32, hardware signature, and LZ4-vs-default compression; sysfs `hibernate_compression_threads`; boot param `hibernate_compression_threads=`.
- Integration role: on-disk image transport. It turns the in-memory snapshot stream into swap pages and reconstructs it on resume, while preserving enough metadata for `hibernate.c` to pick the right restore mode.
- Risks and study notes: correctness hinges on swap signature swapping (`HIBERNATE_SIG` vs original swap sig), extent tracking, and exact header flags; compression paths are multi-threaded and memory-hungry; read path does CRC only for compressed mode here because `SF_CRC32_MODE` is tied to compression in current writer logic.

## `sources/bpf-next/kernel/power/user.c`
- Purpose: `/dev/snapshot` userspace control/data plane for software suspend/resume, exposing ioctls and read/write streaming around the snapshot engine.
- Important symbols: `snapshot_state`, `snapshot_open()`, `snapshot_release()`, `snapshot_read()`, `snapshot_write()`, `snapshot_ioctl()`, `snapshot_set_swap_area()`, `is_hibernate_resume_dev()`.
- Interfaces: misc device `snapshot`; ioctls include freeze/unfreeze, create image, atomic restore, free image, get/set image sizing, swap-page allocation/free, S2RAM, platform support toggle, power-off, and resume swap area selection; compat ioctl support is present.
- Dependencies: `hibernate.c` orchestration helpers, `snapshot.c` streaming/finalization, swap allocator helpers, suspend entry points, PM notifiers, process freezing, and device hotplug/system-transition locks.
- Integration role: privileged userspace alternative to the simple sysfs flow, enabling custom image handling and staged resume logic.
- Risks and study notes: statefulness is centralized in one global `snapshot_state`, so only one session is expected; many ioctls require precise mode/frozen/ready sequencing; resume mode may wait for device probing before writes/ioctls (`need_wait`), which affects userspace timing assumptions.

## `sources/bpf-next/kernel/power/wakelock.c`
- Purpose: userspace-managed wakeup-source registry compatible with Android-style wake locks, exposed through `/sys/power/wake_lock` and `/sys/power/wake_unlock` via `main.c`.
- Important symbols: `struct wakelock`, `pm_show_wakelocks()`, `pm_wake_lock()`, `pm_wake_unlock()`, `wakelock_lookup_add()`, optional GC helpers under `CONFIG_PM_WAKELOCKS_GC`.
- Dependencies: wakeup-source core, rbtrees for name lookup, optional LRU garbage collection, workqueues, and capability checks (`CAP_BLOCK_SUSPEND`).
- Integration role: lets userspace create, activate, timeout, release, and enumerate wakeup blockers that participate in the PM wakeup framework.
- Configuration and interfaces: optional caps on number of wakelocks via `CONFIG_PM_WAKELOCKS_LIMIT`; optional garbage collection via `CONFIG_PM_WAKELOCKS_GC`.
- Risks and study notes: names are the stable key and lookups are exact-length comparisons; unlock of an unknown name returns an error instead of silently creating it; GC only removes inactive locks older than the configured age and runs lazily after enough unlock activity.
