# Research: sources/bpf-next/arch/parisc/kernel/drivers.c

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/drivers.c`
Purpose: PA-RISC platform bus/device discovery, tree construction, driver registration, hardware-path conversion, and diagnostic/QEMU export helpers.

Important symbols/configuration:
- Exports `hppa_dma_ops`.
- Maintains `root` device for `parisc` bus.
- Driver side:
  - `match_device()` matches `parisc_device_id` fields with wildcard support.
  - `register_parisc_driver()` guards duplicate registration and installs bus callbacks.
  - `count_parisc_driver()` counts matching devices for sizing heuristics.
- Device tree side:
  - Creates synthetic/placeholder tree nodes via `create_tree_node()` / `alloc_tree_node()`.
  - `alloc_pa_dev()` probes firmware IODC, fills hardware IDs, HPA resource range, device name, and reserves IOMEM.
  - `hwpath_to_device()` and `device_to_hwpath()` translate between device tree and PA firmware hardware paths.
  - `get_node_path()` and `print_*_hwpath()` serialize paths for parisc and PCI devices.
- Bus walking:
  - `walk_native_bus()` probes 64 possible native-device slots at `0x1000` spacing.
  - `walk_lower_bus()` and `walk_central_bus()` recurse through bus converters / central bus.
- Sysfs/bus integration:
  - Defines `parisc_bus_type`, modalias generation, uevent env vars, device attributes (`irq`, `hw_type`, `hversion`, etc.).
- Debug/QEMU helpers print firmware/device tables.

Dependencies/integration:
- Interacts with PDC firmware, platform hardware descriptions, Linux device model, PCI device tree, I/O resource management, and DMA ops.

Risks/study notes:
- Comments call out topology oddities and discovery order hazards; this code compensates for irregular firmware enumeration.
- Native bus probing may discover devices firmware did not expose, including possibly unwanted/ghost devices.
- Resource-size guess for graphics HPAs is explicitly heuristic.
- `register_parisc_device()` currently does almost nothing beyond already-bound check; actual driver binding relies on generic bus matching.
