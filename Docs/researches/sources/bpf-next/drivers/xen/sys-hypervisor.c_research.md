# Research: sources/bpf-next/drivers/xen/sys-hypervisor.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/sys-hypervisor.c`
- Purpose: builds Xen-specific sysfs attributes under the hypervisor subsystem, surfacing Xen type, guest type, version, UUID, build metadata, features, start flags, and optional PMU controls.
- Important symbols/configuration: `struct hyp_sysfs_attr` wraps attribute callbacks plus per-attribute data; macros `HYPERVISOR_ATTR_RO/RW` generate static attributes; grouped attributes are created under `version`, `compilation`, `properties`, `start_flags`, and optionally `pmu`.
- Dependencies/integration: uses Xen version/platform hypercalls, XenStore fallback for UUID, generic sysfs/kobject plumbing, and `CONFIG_XEN_HAVE_VPMU` for writable PMU mode/features.
- Risks: most paths are straightforward reads, but the file has several dynamic allocations in sysfs show paths and binary-ish output for `buildid`. PMU store paths are privileged control surfaces backed directly by hypercalls.
- Study notes: initialization is split: `hypervisor_subsys_init()` installs custom `sysfs_ops`, then `hyper_sysfs_init()` creates files/groups with rollback on failure. `uuid_show()` is notable because it falls back to XenStore if `XENVER_guest_handle` is unavailable.
