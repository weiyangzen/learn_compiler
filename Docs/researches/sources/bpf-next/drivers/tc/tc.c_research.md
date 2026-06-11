# Research: sources/bpf-next/drivers/tc/tc.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tc/tc.c`
- Purpose: initializes the TURBOchannel bus, probes slots for module PROM signatures, allocates `tc_dev` objects, and registers discovered devices.
- Important symbols/config: global `tc_bus`; `tc_bus_add_devices()` scans each slot using old/new card offsets and PROM patterns; `tc_init()` populates bus resources, reserves memory, and triggers probing.
- Dependencies: architecture hooks from `linux/tc.h` / `asm/io.h` such as `tc_bus_get_info()`, `tc_get_speed()`, `tc_device_get_irq()`, plus driver core and resource management.
- Integration role: this is the platform discovery layer that creates the device objects later matched by `tc-driver.c`.
- Risks: hardware probing uses direct MMIO reads and assumes specific PROM signatures; device size is derived from firmware bytes and compared against slot/ext-slot capacities; `tc_init()` returns `0` even on setup failure, so probing failures do not abort boot.
- Study notes: the main logic is in `tc_bus_add_devices()`. Pay attention to how `resource.start/end` switch between normal and extended slot address spaces.
