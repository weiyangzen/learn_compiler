# Research: sources/bpf-next/drivers/remoteproc/remoteproc_internal.h

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_internal.h`
- Internal cross-file contract for the remoteproc subsystem: helper structs, forward declarations, exported internal APIs, and thin wrappers around optional ops.
- Important symbols: `struct rproc_debug_trace`, `struct rproc_vdev_data`, `rproc_has_feature()`, `rproc_set_feature()`, and the inline wrappers `rproc_prepare_device()`, `rproc_parse_fw()`, `rproc_find_loaded_rsc_table()`, `rproc_get_loaded_rsc_table()`.
- Dependencies: `linux/firmware.h`, IRQ types, and public `struct rproc`/resource-table types from `linux/remoteproc.h`.
- Integration role: keeps internal call sites decoupled from NULL-check boilerplate and centralizes subsystem-private function declarations used across core, virtio, sysfs, debugfs, and platform drivers.
- Risks: wrapper behavior is asymmetric: some default to success/NOP, some default to `-EINVAL` or `NULL`; callers must know which ops are mandatory for a given state.
- Study notes: reading this header first helps map which symbols are framework-private versus platform-driver-supplied.
