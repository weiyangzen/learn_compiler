## `sources/bpf-next/drivers/base/memory.c`
- Purpose: core `/sys/devices/system/memory` implementation for sparse-memory hotplug. It models memory blocks as `struct device`s, exposes sysfs controls, and tracks optional `memory_group`s.
- Important symbols/config: `memory_subsys`, `memory_blocks`/`memory_groups` xarrays, `sections_per_block`, `memory_block_size_bytes()` (`__weak`), `memory_block_online()` / `memory_block_offline()`, `create_memory_block_devices()`, `memory_dev_init()`. Heavy feature gating around `CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_ARCH_MEMORY_PROBE`, `CONFIG_NUMA`, `CONFIG_CRASH_HOTPLUG`.
- Dependencies/integration: relies on MM hotplug helpers such as `online_pages()`, `offline_pages()`, `zone_for_pfn_range()`, `mhp_*memmap_on_memory()`, and node integration via `unregister_memory_block_under_nodes()` / `memory_block_add_nid_early()`. Sysfs attributes drive `device_online()` / `device_offline()`.
- Risks: hotplug ordering and accounting are delicate. `altmap` handling changes vmemmap accounting; multi-zone or multi-node blocks intentionally disable safe offlining (`mem->zone == NULL`); rollback paths in block creation/removal and state changes are easy regression points. `find_memory_block_by_id()` takes a device reference, so callers must `put_device()`.
- Study notes: read this with `include/linux/memory.h`, `mm/memory_hotplug*`, and node sysfs code. Pay attention to state transitions (`MEM_OFFLINE`, `MEM_GOING_OFFLINE`, `MEM_ONLINE`) and to the distinction between early-boot memory block discovery and later hotplug-created blocks.

## `sources/bpf-next/drivers/base/module.c`
- Purpose: manages sysfs relationships between a driver and its owning module or synthetic built-in module entry.
- Important symbols/config: `module_add_driver()`, `module_remove_driver()`, `make_driver_name()`, `module_create_drivers_dir()`. Creates `module` backlink under the driver kobject and a `drivers/<bus:name>` link under the module kobject.
- Dependencies/integration: uses `lookup_or_create_module_kobject()` for built-in drivers (`drv->mod_name`) and records the resulting `mkobj` in `drv->p->mkobj`.
- Risks: cleanup paths matter because two links are created in different kobjects. Built-in-driver handling depends on `drv->p` private storage already existing. The local mutex only serializes `drivers_dir` creation, not broader driver lifetime.
- Study notes: this file is small but important for sysfs topology; read together with driver core private structures in `drivers/base/base.h` and module kobject code.

## `sources/bpf-next/drivers/base/node.c`
- Purpose: implements `/sys/devices/system/node`, including per-node stats, CPU/memory links, heterogeneous memory access relationships, and optional memory-side cache descriptors.
- Important symbols/config: `node_subsys`, `node_devices[]`, `register_node()`, `unregister_node()`, `register_cpu_under_node()`, `register_memory_blocks_under_nodes()`, `node_read_meminfo()/numastat()/vmstat()/distance()`. Feature-heavy around `CONFIG_MEMORY_HOTPLUG`, `CONFIG_HMEM_REPORTING`, `CONFIG_NUMA`, `CONFIG_MEMORY_FAILURE`.
- Dependencies/integration: consumes memory-block devices from `memory.c`, memblock topology for early RAM, VM/node accounting APIs, hugetlb/compaction/reclaim registration hooks, and sysfs groups for CPU and memory-node relationships.
- Risks: sysfs link symmetry must stay balanced. Early-memory node/zone inference is heuristic and explicitly invalidates `mem->zone` for multi-node/multi-zone blocks. HMEM performance attrs are partially dynamic: files are added after access-class device creation and updated with `sysfs_notify()`.
- Study notes: good entry point for NUMA exposure policy. Track the distinction between node devices themselves, per-access child devices (`access%u`), and optional `memory_side_cache/indexN` devices.

## `sources/bpf-next/drivers/base/physical_location.c`
- Purpose: populates and exposes a device’s ACPI-derived physical-location metadata in sysfs.
- Important symbols/config: `dev_add_physical_location()`, `dev_attr_physical_location_group`, and the attribute show functions for `panel`, `vertical_position`, `horizontal_position`, `dock`, `lid`.
- Dependencies/integration: depends on ACPI companion presence and `acpi_get_physical_device_location()`. It allocates `dev->physical_location` and expects some higher-level device setup to attach the exported attribute group.
- Risks: only ACPI-backed devices participate; callers must ensure the allocated `dev->physical_location` is released with normal device lifetime. String mapping is intentionally lossy: unknown enum values become `"unknown"`.
- Study notes: this is pure presentation logic; the real data source is ACPI PLD parsing.

## `sources/bpf-next/drivers/base/physical_location.h`
- Purpose: thin interface layer for physical-location support, compiled out cleanly when ACPI is disabled.
- Important symbols/config: `dev_add_physical_location()` declaration and `dev_attr_physical_location_group`; `#ifdef CONFIG_ACPI` provides either real declarations or inert stubs.
- Dependencies/integration: callers can unconditionally reference the API and attribute group without sprinkling their own `#ifdef CONFIG_ACPI`.
- Risks: the non-ACPI stub defines an empty attribute group, so code must still avoid assuming data was populated.
- Study notes: this header is an example of driver-core feature gating via zero-cost stubs.

## `sources/bpf-next/drivers/base/pinctrl.c`
- Purpose: driver-core helper that acquires a device’s pinctrl handle and selects initial/default states before probe.
- Important symbols/config: `pinctrl_bind_pins()`, `dev->pins`, `PINCTRL_STATE_DEFAULT`, `PINCTRL_STATE_INIT`, and optional `PINCTRL_STATE_SLEEP` / `PINCTRL_STATE_IDLE` under `CONFIG_PM`.
- Dependencies/integration: sits on the probe path; uses devres (`devm_kzalloc`, `devm_pinctrl_get`, `devm_pinctrl_put`) and the pinctrl consumer API.
- Risks: error handling is intentionally permissive. Missing pinctrl/default/init states mostly degrade to success, but `-EPROBE_DEFER` and `-EINVAL` propagate. `dev->of_node_reused` short-circuits binding entirely, which matters for devices reusing another node’s firmware description.
- Study notes: study alongside probe flow in device core and pinctrl state naming conventions; this code is about policy, not pin controller mechanics.

## `sources/bpf-next/drivers/base/platform-msi.c`
- Purpose: helper layer for platform-device MSI setup using the generic MSI domain framework.
- Important symbols/config: `platform_device_msi_init_and_alloc_irqs()`, `platform_device_msi_free_irqs_all()`, `platform_msi_template`, and the temporary `platform_msi_write_msi_msg()` indirection via `chip_data`.
- Dependencies/integration: requires a parent MSI domain in `dev->msi.domain`; creates a child device MSI domain with `msi_create_device_irq_domain()` and allocates vectors via `msi_domain_alloc_irqs_range()`.
- Risks: relies on storing `irq_write_msi_msg_t` callback in domain/chip data as a migration shim; that coupling is easy to break if irq-chip expectations change. Input validation is minimal: no parent domain or callback means `-EINVAL`.
- Study notes: read with generic MSI domain internals; the important idea is that platform devices get a per-device MSI domain layered on an existing parent.

## `sources/bpf-next/drivers/base/platform.c`
- Purpose: main implementation of the platform bus: resource lookup, IRQ lookup/affinity, device allocation/registration, driver registration/probing, suspend/resume glue, DMA/IOMMU configuration, modalias/uevent support, and bus matching.
- Important symbols/config: `platform_bus_type`, `platform_bus`, `platform_get_resource*()`, `platform_get_irq*()`, `platform_device_alloc/add/register/unregister/register_full()`, `__platform_driver_register()`, `__platform_driver_probe()`, `__platform_create_bundle()`, PM helpers, and `platform_bus_init()`. Conditional behavior spans OF, ACPI, IOMEM, PM, IOMMU, SPARC.
- Dependencies/integration: central junction between firmware description (OF/ACPI/fwnode), generic device core, resource tree management, IRQ framework, PM domains, DMA configuration, and IOMMU default domains.
- Risks: many lifetime edges. `platform_device_add()` claims resources before `device_add()` and must unwind correctly; `PLATFORM_DEVID_AUTO` uses an `ida` that must be freed on every failure/removal path; `__platform_driver_probe()` explicitly forbids deferred probing and rewrites `.probe` after first registration; IRQ lookup mixes OF, ACPI, resource flags, and GPIO fallback semantics.
- Study notes: this file is foundational. Break it into themes when reading: resource/IRQ helpers, device object lifetime, driver registration patterns, PM wrappers, and bus matching/firmware integration.

## `sources/bpf-next/drivers/base/power/Makefile`
- Purpose: build map for `drivers/base/power`.
- Important symbols/config: `obj-$(CONFIG_PM)` selects `sysfs.o generic_ops.o common.o qos.o runtime.o wakeirq.o`; `CONFIG_PM_SLEEP` adds `main.o wakeup.o wakeup_stats.o`; `CONFIG_PM_TRACE_RTC`, `CONFIG_HAVE_CLK`, and KUnit configs add optional objects/tests. `ccflags-$(CONFIG_DEBUG_DRIVER) := -DDEBUG`.
- Dependencies/integration: reflects the split between always-on PM core pieces, sleep-specific orchestration, optional clock helpers, and KUnit coverage.
- Risks: build-time feature combinations matter; readers should not assume all referenced APIs exist in all configs.
- Study notes: use this file to understand which PM pieces are runtime-only vs system-sleep-only.

## `sources/bpf-next/drivers/base/power/clock_ops.c`
- Purpose: manages per-device clocks used by PM, including list ownership, suspend/resume sequencing, and optional notifier-based auto-setup.
- Important symbols/config: under `CONFIG_PM_CLK`, key pieces are `struct pm_clock_entry`, `pm_clk_add()/remove_clk()`, `pm_clk_create()/destroy()`, `pm_clk_suspend()/resume()`, `pm_clk_runtime_suspend()/resume()`, and `pm_clk_add_notifier()`. Without `CONFIG_PM_CLK`, the notifier degrades to brute-force enable/disable behavior.
- Dependencies/integration: depends on `pm_subsys_data` from `common.c`, generic PM callbacks, clk framework, OF clock enumeration, and bus notifiers. Locking mixes `psd->lock` and `psd->clock_mutex` to handle operations that may sleep.
- Risks: concurrency is the hard part. `clock_op_might_sleep` switches runtime behavior between spinlock-only and mutex-based paths; misuse in atomic context returns `-EPERM`. Status transitions (`ACQUIRED/PREPARED/ENABLED`) and `enabled_when_prepared` encode subtle clk-provider behavior.
- Study notes: start from the locking helpers, then the lifecycle of `pm_clock_entry`, then the suspend/resume traversal. This file is mostly about safe clock ownership under PM.

## `sources/bpf-next/drivers/base/power/common.c`
- Purpose: shared PM helpers for per-device PM subsystem data and PM-domain attach/detach flows.
- Important symbols/config: `dev_pm_get_subsys_data()/put_subsys_data()`, `dev_pm_domain_attach()`, `dev_pm_domain_attach_by_id()/by_name()`, `dev_pm_domain_attach_list()/detach_list()`, `devm_pm_domain_attach_list()`, `dev_pm_domain_set()`, `dev_pm_domain_set_performance_state()`.
- Dependencies/integration: bridges driver core with ACPI PM domains, generic power domains (`genpd`), device links, and required-OPP configuration. `pm_clk_init()` is triggered when new `pm_subsys_data` is created.
- Risks: only one direct `dev->pm_domain` is allowed, so multi-domain cases create virtual devices. Attach-list rollback is nontrivial because it must clear OPP config, delete links, and detach each PD device in reverse on failure.
- Study notes: this file is the policy layer above backend PM-domain providers; read it with `include/linux/pm_domain.h` and OPP APIs.

## `sources/bpf-next/drivers/base/power/generic_ops.c`
- Purpose: boilerplate dispatchers that forward PM callbacks from subsystems to a bound driver’s `dev_pm_ops`.
- Important symbols/config: `CALL_PM_OP` macro and wrappers like `pm_generic_runtime_suspend()`, `pm_generic_suspend()`, `pm_generic_resume_noirq()`, `pm_generic_complete()`. Gated by `CONFIG_PM` and `CONFIG_PM_SLEEP`.
- Dependencies/integration: used by buses/classes/types that want standard PM forwarding behavior instead of duplicating callback selection.
- Risks: intentionally thin; it only checks whether driver and operation exist. Any policy beyond direct forwarding must live elsewhere.
- Study notes: useful as a reference for what “generic PM forwarding” means in the driver core.

## `sources/bpf-next/drivers/base/power/main.c`
- Purpose: core device power-management orchestrator for system sleep/hibernate transitions. It owns device ordering, async execution, callback dispatch, watchdogs, and transitions across prepare/suspend/late/noirq/resume/complete phases.
- Important symbols/config: global lists `dpm_list`, `dpm_prepared_list`, `dpm_suspended_list`, `dpm_late_early_list`, `dpm_noirq_list`; `device_pm_add()/remove()`, `dpm_prepare()`, `dpm_suspend*()`, `dpm_resume*()`, `dpm_complete()`, `device_pm_check_callbacks()`, `dev_pm_skip_suspend()/resume()`. Extensive config gating around sleep, hibernate callbacks, async, watchdog, cpufreq/devfreq/thermal.
- Dependencies/integration: drives callbacks from PM domains, device type/class/bus, and driver PM ops; coordinates with runtime PM, device links, wake IRQ handling, suspend tracing, async framework, and probe blocking.
- Risks: this is highly stateful code. Ordering depends on parent/child and supplier/consumer relationships, not just tree ancestry. Flags like `direct_complete`, `smart_suspend`, `must_resume`, and `work_in_progress` are subtle. Error rollback differs by phase and can resume partial state. Async paths rely on completions and careful refcounting to survive device deletion during callbacks.
- Study notes: read phase-by-phase rather than top-to-bottom. First understand list transitions, then per-device callback selection, then async dependency waiting, then optimization flags (`direct_complete`, `smart_suspend`).

## `sources/bpf-next/drivers/base/power/power.h`
- Purpose: internal header for driver-core PM support, exposing init helpers, wake-IRQ types, sysfs hooks, DPM list helpers, and config-dependent stubs.
- Important symbols/config: `device_pm_init_common()`, `pm_runtime_early_init()`, `struct wake_irq`, wake-IRQ helpers, sysfs declarations, `device_pm_sleep_init()`, `device_pm_add()/remove()`, `to_device()`, `device_pm_init()`. Behavior changes substantially across `CONFIG_PM`, `CONFIG_PM_SLEEP`, and `CONFIG_BPF_SYSCALL`.
- Dependencies/integration: ties together the PM runtime layer, system-sleep orchestration in `main.c`, wakeup sysfs, and optional BPF wakeup-source hooks.
- Risks: many APIs degrade to no-ops or alternate semantics under disabled configs; callers must respect that this header is mostly internal glue, not a stable external contract.
- Study notes: use this as the map of cross-file PM entry points and feature stubs.

## `sources/bpf-next/drivers/base/power/qos-test.c`
- Purpose: KUnit coverage for frequency QoS aggregation behavior.
- Important symbols/config: `freq_qos_test_min()`, `freq_qos_test_maxdef()`, `freq_qos_test_readd()`, registered in `pm_qos_test_module`.
- Dependencies/integration: exercises `freq_constraints_init()`, `freq_qos_add_request()`, `freq_qos_update_request()`, `freq_qos_remove_request()`, and `freq_qos_read_value()`.
- Risks: narrow scope. It validates min/max aggregation semantics and request reuse after removal, but not device-scoped PM QoS wrappers from `qos.c`.
- Study notes: useful for expected return-value conventions: many QoS APIs return `1` when aggregate value changes and `0` otherwise.

## `sources/bpf-next/drivers/base/power/qos.c`
- Purpose: per-device PM QoS implementation for resume latency, latency tolerance, min/max frequency constraints, flags, notifier chains, and sysfs exposure of user-owned requests.
- Important symbols/config: `dev_pm_qos_add/update/remove_request()`, `dev_pm_qos_add/remove_notifier()`, `dev_pm_qos_expose_*()` / `hide_*()`, `dev_pm_qos_update_user_latency_tolerance()`, `dev_pm_qos_constraints_allocate()/destroy()`, and internal `apply_constraint()`. Global mutexes `dev_pm_qos_mtx` and `dev_pm_qos_sysfs_mtx` serialize core and sysfs-facing paths.
- Dependencies/integration: uses generic PM QoS core (`pm_qos_*`), frequency QoS helpers, runtime PM around flag exposure, sysfs helper functions from `sysfs.c`, and device power state storage (`dev->power.qos`).
- Risks: lifetime and locking are central. `dev->power.qos` can be `NULL`, valid, or `ERR_PTR(-ENODEV)` during teardown. User-space exposure helpers create hidden kernel-owned requests and must keep sysfs state in sync with request ownership. Latency-tolerance requests are only valid if `dev->power.set_latency_tolerance` exists.
- Study notes: separate the problem into three layers: constraint container allocation, request mutation semantics, and user-space exposure wrappers.

## `sources/bpf-next/drivers/base/power/runtime-test.c`
- Purpose: KUnit tests for runtime PM edge semantics and return codes.
- Important symbols/config: tests cover refcount depth (`pm_runtime_depth_test`), already-suspended behavior, idle behavior, disabled-runtime-PM behavior, runtime-error handling, and a common probe-active sequence. Uses `kunit_device_register()`.
- Dependencies/integration: exercises the runtime PM core through public APIs like `pm_runtime_enable()`, `pm_runtime_get_sync()`, `pm_runtime_put_sync()`, `pm_runtime_idle()`, `pm_request_*()`, `pm_runtime_set_active()`, and `pm_runtime_set_suspended()`.
- Risks: test expectations encode subtle API contracts, especially non-error positive returns like `1` for “already active/suspended” and `-EACCES`/`-EINVAL` behavior when disabled or in error state.
- Study notes: this is a good behavioral spec for runtime PM callers; read it when reasoning about what the PM core promises to drivers.
