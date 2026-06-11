# Research: sources/bpf-next/drivers/dio/dio.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dio/dio.c`
- Purpose: implements DIO bus discovery on HP300, board naming, resource registration, device instantiation, and a pre-scan `dio_find()` helper.
- Key symbols/config: global `struct dio_bus dio_bus`; optional `CONFIG_DIO_CONSTANTS` name table; `dio_find()`, `dio_init()`, `dio_scodetophysaddr()`.
- Dependencies/integration: depends heavily on `linux/dio.h` macros for ID extraction, address calculation, bus holes, board size, and IPL. Registers the bus device, reserves I/O memory resources, then registers each discovered `dio_dev`.
- Risks/study notes: scanning mixes direct virtual addressing for DIO and `ioremap()` for DIO-II. Device names and sysfs files are created per select code. Early-fault-safe probing uses `copy_from_kernel_nofault()` before reading ID bytes. Study the lifetime around `device_register()` and `put_device()`; failures after discovery continue scanning rather than aborting the whole bus.
