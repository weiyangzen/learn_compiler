# Research: sources/bpf-next/drivers/base/topology.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/topology.c`
- Purpose: exports CPU topology and capacity information through sysfs.
- Important symbols/config: generated `*_show` and `*_read` helpers, `topology_attr_group`, CPU hotplug setup via `cpuhp_setup_state()`, per-CPU `cpu_scale`, `cpu_capacity` sysfs file.
- Dependencies: CPU topology APIs (`topology_*`), cpumask alloc/print helpers, CPU hotplug state machine, device/sysfs core.
- Integration role: adds `/sys/devices/system/cpu/cpu*/topology/*` binary/text attributes and a separate `cpu_capacity` attribute for scheduler capacity.
- Risks/study notes: feature visibility is compile-time conditional (`TOPOLOGY_*_SYSFS`); `cpu_capacity_sysctl_add()` ignores `device_create_file()` failure and still returns 0, so sysfs creation problems are not surfaced.
