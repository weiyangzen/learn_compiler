# Research: sources/bpf-next/scripts/dtc/libfdt/fdt.h

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt.h`
- Purpose: public on-disk-format definitions for flattened device trees.
- Important symbols/config: defines `struct fdt_header`, `struct fdt_reserve_entry`, `struct fdt_node_header`, `struct fdt_property`, magic/tag constants, and versioned header sizes.
- Dependencies/integration: consumed by libfdt and dtc; relies on `fdt32_t`/`fdt64_t` types from `libfdt_env.h`.
- Risks: this is structural ABI: field layout, constant values, and version sizes must stay stable for DTB compatibility.
- Study notes: `FDT_V16_SIZE` equals `FDT_V3_SIZE`; version 17 adds `size_dt_struct`.
