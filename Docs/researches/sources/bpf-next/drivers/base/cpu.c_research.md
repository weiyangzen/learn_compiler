# Research: sources/bpf-next/drivers/base/cpu.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/cpu.c`
- Purpose: implements the `cpu` bus/subsystem, CPU device registration, root `/sys/devices/system/cpu` attributes, and optional hotplug / crash-dump / vulnerability reporting.
- Important symbols: `cpu_subsys`, `register_cpu()`, `unregister_cpu()`, `get_cpu_device()`, `cpu_device_create()`, `cpu_dev_init()`, per-CPU `cpu_sys_devices`, and weak arch hooks `arch_register_cpu()`, `arch_unregister_cpu()`, `arch_cpu_is_hotpluggable()`.
- Configuration pivots: `CONFIG_HOTPLUG_CPU` enables bus `.online/.offline`, retry logic around `cpu_device_up()`, and sysfs `probe`/`release`; `CONFIG_CRASH_DUMP` adds `crash_notes*`; `CONFIG_GENERIC_CPU_AUTOPROBE` adds `modalias` and uevent content; `CONFIG_GENERIC_CPU_VULNERABILITIES` creates `/sys/devices/system/cpu/vulnerabilities/*`; `CONFIG_GENERIC_CPU_DEVICES` provides default per-CPU objects.
- Dependencies: driver core (`device_register`, `subsys_system_register`), topology/NUMA (`cpu_to_node`, node registration), PM QoS, tick isolation (`tick_nohz_cpu_hotpluggable`, `tick_nohz_full_mask`), and arch-specific CPU feature reporting.
- Integration role: this is the bridge between architecture CPU enumeration and generic driver-core/sysfs representation. Other code can fetch CPU devices via `get_cpu_device()` and attach attributes/children under them.
- Risks / study notes: the hotplug retry path intentionally tolerates transient `-EBUSY`; `cpu_device_release()` is intentionally empty because CPU devices may be statically allocated; `common_cpu_attr_groups` and `hotplugable_cpu_attr_groups` are currently identical here, so hotpluggability mainly affects `dev.offline_disabled`; vulnerability show functions default to weak `"Not affected"` fallbacks unless arch code overrides them.
