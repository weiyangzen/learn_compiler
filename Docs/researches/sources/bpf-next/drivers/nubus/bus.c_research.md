# Research: sources/bpf-next/drivers/nubus/bus.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/nubus/bus.c`
- **Purpose:** Implements the Linux `bus_type` for NuBus devices and simple driver/device registration helpers.
- **Important symbols/config:** `nubus_bus_type`, `nubus_driver_register()`, `nubus_device_register()`, and `nubus_proc_show()`. `nubus_device_release()` also tears down functional-resource list entries belonging to the released board.
- **Dependencies:** Uses generic driver core (`struct bus_type`, `driver_register`, `device_register`), DMA mask setup, and the global `nubus_func_rsrcs` list defined elsewhere.
- **Integration role:** Provides the runtime bus that discovered NuBus boards attach to, letting `struct nubus_driver` probe/remove against `struct nubus_board`.
- **Risks:** `nubus_device_release()` walks the global `nubus_func_rsrcs` without visible locking, assuming teardown is serialized by device core / boot-time usage. DMA mask is hard-coded to 32-bit coherent DMA.
- **Study notes:** This file is intentionally thin; most interesting behavior is in how enumeration populates `struct nubus_board` and `nubus_func_rsrcs` before `nubus_device_register()` is called.
