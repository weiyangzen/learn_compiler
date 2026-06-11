# Research: sources/bpf-next/drivers/firewire/core-device.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/core-device.c`
- Purpose: handles device discovery/probing from config ROMs, sysfs attribute generation, unit-device enumeration, device lifecycle across bus resets, and FireWire bus matching/modalias logic.
- Important symbols: CSR parsing helpers `fw_csr_iterator_*()`, `fw_csr_string()`, `search_directory()/search_leaf()`, `get_modalias_ids()`, `fw_bus_type`, `fw_device_rwsem`, `fw_device_xa`, `fw_workqueue`, and work handlers `fw_device_init/refresh/update/shutdown()`.
- Dependencies: consumes topology/node events from `core-topology.c`, transactions for ROM reads and CSR writes, cdev update hooks, and bus/unit driver metadata from `<linux/mod_devicetable.h>`.
- Integration role: translates topology-level nodes into Linux devices: one `fw_device` per node and child `fw_unit` devices for unit directories in the configuration ROM. It also supplies sysfs attributes and modalias strings used for module autoloading.
- Sysfs/config ROM handling: `init_fw_attribute_group()` dynamically includes only attributes whose `show()` succeeds against the current ROM shape, allowing per-device attribute variation. Legacy AV/C vendor-directory layouts are handled explicitly in both attribute resolution and modalias ID extraction.
- Risks: config ROM parsing is retry-heavy and tolerant of malformed firmware, but complexity is high. `read_config_rom()` uses a DFS-like stack over ROM offsets and silently overwrites unsupported/out-of-range entries with zeroed fake immediates. Concurrency around `config_rom`, `config_rom_length`, and `unit->directory` depends on `fw_device_rwsem`.
- Quirk handling: detects IRM 1394-1995-only and Canon bus-manager quirks from the bus info block, plus device-specific root-directory signatures for invalid pending-code ACKs and unstable S400 operation.
- Study notes: rediscovery logic can revive a previously `FW_DEVICE_GONE` device if bus info and root header match; it swaps node associations instead of creating a fresh device, then schedules an update.
