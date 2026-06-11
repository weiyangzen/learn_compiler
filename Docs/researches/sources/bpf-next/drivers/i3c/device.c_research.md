# Research: sources/bpf-next/drivers/i3c/device.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/device.c`
- Purpose: exported API layer for I3C client drivers and driver registration.
- Important symbols/config: transfer helpers (`i3c_device_do_xfers()`, `i3c_device_do_setdasa()`), IBI lifecycle (`request/enable/disable/free`), ID matching (`i3c_device_match_id()`), `i3c_driver_register_with_owner()`.
- Dependencies: internal locking/runtime-PM helpers from `internals.h`, `struct i3c_dev_desc` ownership maintained by the core, and PID field macros from public I3C headers.
- Integration role: wraps core operations with bus runtime-PM and normal-use locking, translating between `struct i3c_device` seen by client drivers and internal descriptors used by master controllers.
- Risks: most APIs return `-ENOENT` if `dev->desc` disappeared; `i3c_device_disable_ibi()` and `enable_ibi()` have asymmetric runtime-PM put logic tied to `i3c_bus_rpm_ibi_allowed()`; `i3c_device_do_xfers()` validates only nonzero length and `data.in`, so callers must pass the right union member for writes.
- Study notes: `i3c_device_match_id()` refuses part/extra-info matches when the PID lower 32 bits are randomized; supported transfer modes are computed from master HDR capabilities plus mandatory SDR.
