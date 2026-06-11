# Research: sources/bpf-next/arch/parisc/kernel/hardware.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/hardware.c`
- Purpose: static hardware identification database plus CPU-model decoding helpers for PA-RISC systems and devices.
- Important symbols/config: `hp_hardware_list[] __initdata` maps `(hw_type, hversion, sversion)` triples to human-readable names; `hp_cpu_type_mask_list[] __initdata` maps masked CPU model values to `enum cpu_type`; `cpu_name_version` exposes display strings per `cpu_type`; `parisc_hardware_description()` and `parisc_get_cpu_type()` are the main lookup helpers.
- Dependencies: uses `asm/hardware.h` types like `struct hp_hardware`, `struct parisc_device_id`, and `enum cpu_type`. Everything is boot-time oriented via `__initdata` / `__init`.
- Integration role: device inventory and CPU setup code can turn firmware IDs into readable model names and normalized CPU family types without hardcoding logic in multiple places.
- Risks/study notes: table-driven and manually curated, so omissions/duplicates are a maintenance risk; lookups are linear scans; fallback naming in `parisc_hardware_description()` is intentionally limited and only covers a few generic classes when exact matches are absent; `parisc_get_cpu_type()` panics if no mask matches.
