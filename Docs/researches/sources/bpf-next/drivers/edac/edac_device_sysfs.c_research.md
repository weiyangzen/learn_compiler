# Research: sources/bpf-next/drivers/edac/edac_device_sysfs.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/edac_device_sysfs.c`
- Purpose and integration: sysfs/kobject implementation for `edac_device`; it builds the controller object under the EDAC bus, optional per-device custom attrs, per-instance directories, per-block directories, and a symlink to the backing kernel device.
- Important symbols and dependencies: top-level control attrs `log_ue`, `log_ce`, `panic_on_ue`, and `poll_msec`; ktypes and sysfs ops for controller, instance, and block objects; `edac_device_create_sysfs()` adds main attrs, creates the `device` symlink, and constructs the full instance/block tree; `edac_device_register_sysfs_main_kobj()` owns the module refcount through the root kobject lifecycle.
- Risks and study notes: store paths use `simple_strtoul()` and do not enforce a minimum poll interval, unlike the MC sysfs path; error unwinding relies heavily on kobject reference choreography, so ownership bugs here would be lifecycle-sensitive rather than compile-time obvious.
