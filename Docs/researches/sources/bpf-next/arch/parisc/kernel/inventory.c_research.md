# Research: sources/bpf-next/arch/parisc/kernel/inventory.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/inventory.c`
- Purpose: firmware-driven memory and device discovery for three PA-RISC firmware families: PAT, SYSTEM_MAP, and legacy “Snake”.
- Important symbols/config: `pdc_type` is the detected firmware mode; `setup_pdc()` probes `pdc_system_map_find_mods()`, PAT cell APIs, then falls back to CPU bus-id heuristics; memory population flows through `set_pmem_entry()`, `pagezero_memconfig()`, `pat_memconfig()`, or `sprockets_memconfig()`; device enumeration uses `pat_inventory()`, `system_map_inventory()`, and `snake_inventory()`.
- Dependencies: depends heavily on wrapper APIs from `firmware.c`, global `pmem_ranges`, PARISC device allocation/registration (`alloc_pa_dev`, `register_parisc_device`, `walk_central_bus`), and optional `FW_CFG_SYSFS` support for QEMU.
- Integration role: establishes the arch’s canonical physical memory map and the registered parisc device tree early in boot. It also records PAT cell metadata and enables PxTLB serialization when Merced bus hardware is found.
- Risks/study notes: memory-range validation is strict and panics on page-size misalignment; multiple paths degrade to page-zero-only memory discovery when richer firmware calls fail; PAT parsing intentionally filters to “usable RAM” descriptors only; legacy Snake discovery is heuristic and limited to top-level BA plus function scans.
