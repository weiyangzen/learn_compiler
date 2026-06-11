# Research: sources/bpf-next/drivers/base/init.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/init.c`
- Purpose: top-level initialization sequencing for the driver model.
- Important symbols: `driver_init()`.
- Initialization order visible here: backing-dev/devtmpfs/devices/buses/classes/firmware/hypervisor first, then faux bus, OF/software nodes, platform/auxiliary buses, memory/node/CPU/container devices.
- Dependencies: many subsystems, all via direct init function calls.
- Integration role: defines the boot-time construction order of driver-core infrastructure; later code assumes these roots/buses/classes exist.
- Risks / study notes: ordering is deliberate. `faux_bus_init()` is treated as “core core” follow-up rather than an optional late feature, and `cpu_dev_init()` happens after node/memory device init.
