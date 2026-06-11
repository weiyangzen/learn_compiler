# Research: sources/bpf-next/drivers/char/agp/uninorth-agp.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/uninorth-agp.c`
- Purpose: Apple UniNorth/U3 AGP bridge driver for PowerMac systems, including custom GATT allocation, TLB invalidation, and PM hooks.
- Important symbols: globals `uninorth_rev`, `is_u3`, `scratch_value`, module param `aperture`; `uninorth_configure()`, `uninorth_insert_memory()`, `uninorth_tlbflush()`, `uninorth_agp_enable()`; custom GATT alloc/free `uninorth_create_gatt_table()` / `uninorth_free_gatt_table()`; PM helpers `agp_uninorth_suspend()` / `agp_uninorth_resume()`.
- Dependencies: OF device tree lookup, PowerPC cache maintenance and PMAC hooks, generic AGP alloc/destroy helpers, and UniNorth/U3 config registers.
- Integration role: provides Apple-specific aperture/GART behavior and platform power-management integration while still registering as a normal AGP bridge.
- Risks: `uninorth_configure()` forcibly sets `agp_bridge->gart_bus_addr = 0` as a hardware workaround; PM support bypasses normal PCI PM and is invoked by platform video code; aperture size parsing from module parameter is permissive but limited to table values.
- Study notes: distinguish legacy UniNorth from U3 via `is_u3`; GATT entries differ in format (`cpu_to_le32` vs high-bit physical-page encoding).
