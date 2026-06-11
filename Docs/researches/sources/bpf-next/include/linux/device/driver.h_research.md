# Research: sources/bpf-next/include/linux/device/driver.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device/driver.h`
- Purpose: driver-core definition of `struct device_driver` and related registration/iteration APIs.
- Important symbols/config: `enum probe_type`, `struct device_driver`, driver registration/find/wait APIs, driver attributes, override helper, device iteration/find helpers, deferred probe APIs, and `module_driver` / `builtin_driver` convenience macros.
- Dependencies/integration: this is the driver half of the device/bus/driver-core triad, wired into buses, PM, module ownership, OF/ACPI matching, and sysfs.
- Risks/study notes: `probe_type` materially changes probing behavior and boot-time parallelism. The comment on `p_cb.post_unbind_rust` shows ongoing Rust-specific extension inside otherwise generic C driver-core structures. `sync_state` semantics mirror those in `struct device`/`struct bus_type` and are easy to mis-handle.
