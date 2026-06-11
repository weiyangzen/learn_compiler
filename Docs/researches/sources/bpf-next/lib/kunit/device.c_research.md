# Research: sources/bpf-next/lib/kunit/device.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/device.c`
- Purpose: KUnit-managed fake device and driver helpers built on a dedicated `kunit` bus.
- Important symbols/config: `kunit_bus_init/shutdown`, `kunit_driver_create`, `kunit_device_register_with_driver`, `kunit_device_register`, `kunit_device_unregister`; wrappers use KUnit actions for cleanup.
- Dependencies: driver core, DMA mask setup, KUnit resource/action allocators, internal bus declarations.
- Integration role: gives tests realistic `struct device`/`struct device_driver` instances without relying on external hardware or buses.
- Risks: `kunit_device_register_with_driver()` currently ignores the supplied `drv` beyond registration context and just returns a device on the bus; binding behavior must come from driver core matching elsewhere. Automatic cleanup assumes KUnit action tracking remains intact.
- Study notes: each fake device is parented under a root device named `"kunit"` and defaults to a 32-bit coherent DMA mask.
