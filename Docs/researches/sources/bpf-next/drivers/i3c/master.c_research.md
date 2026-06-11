# Research: sources/bpf-next/drivers/i3c/master.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master.c`
- Purpose: central I3C core implementation: bus registration, device discovery, CCC orchestration, IBI infrastructure, I2C compatibility adapter exposure, sysfs, and master-controller registration.
- Important symbols/config: bus locks (`i3c_bus_maintenance_lock()` vs `i3c_bus_normaluse_lock()`), address-slot bookkeeping, DAA flow (`i3c_master_do_daa[_ext]()`), master registration/unregistration, generic IBI pool helpers, sysfs attributes (`mode`, `current_master`, `hotjoin`, `do_daa`, etc.).
- Dependencies: Linux device/bus model, notifier chains, runtime PM, OF population, I2C core, workqueues, DMA API, and master-controller ops supplied by hardware drivers.
- Integration role: this is the subsystem hub. Hardware master drivers call `i3c_master_register()` with ops; client drivers use exported APIs from `device.c`; the core manages bus topology, dynamic/static address conflicts, device objects, I2C child adapter bridging, and hot-join/IBI handling.
- Risks: many flows assume callers hold the correct bus lock; dynamic-address reservation is subtle because `init_dyn_addr` uses an extended slot status to preserve preferred addresses; duplicate-device recovery in `i3c_master_add_i3c_dev_locked()` tries to preserve device objects and IBI state across readdressing, which is correctness-critical; several cleanup paths depend on runtime-PM availability.
- Study notes: `i3c_master_bus_init()` mirrors the spec order closely; address-slot management is a core concept worth tracing first; the I2C bridge uses a notifier on the I2C bus to keep runtime-created clients mirrored into the I3C master’s internal tables.
