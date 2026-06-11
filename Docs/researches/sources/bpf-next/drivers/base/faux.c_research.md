# Research: sources/bpf-next/drivers/base/faux.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/faux.c`
- Purpose: defines a minimal “faux” bus for devices that need driver-core lifecycle/sysfs integration without real hardware bus matching.
- Important symbols: `struct faux_object`, `faux_device_create_with_groups()`, `faux_device_create()`, `faux_device_destroy()`, `faux_bus_init()`, and the single built-in `faux_driver`.
- Design: all devices match one driver (`faux_match()` always returns true); probe/remove simply dispatch to caller-supplied `faux_device_ops` and optionally add/remove sysfs groups.
- Dependencies: generic bus/device/driver registration, `device_add_groups()`, and a root device `faux_bus_root`.
- Integration role: initialized from `driver_init()` after core driver model setup; provides a generic container for synthetic kernel devices that still want normal probe/remove timing.
- Risks / study notes: creation only succeeds if `device_add()` also results in successful binding/probe, checked via `dev->driver`; `faux_device_destroy()` uses `device_del()` plus final `put_device()` rather than `device_unregister()`; comments make clear probe callbacks may run before the create function returns.
