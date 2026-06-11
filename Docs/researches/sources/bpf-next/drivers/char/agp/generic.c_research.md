# Research: sources/bpf-next/drivers/char/agp/generic.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/generic.c`
- Purpose: generic AGPGART backend shared by chipset drivers; owns `agp_memory` lifecycle, GATT allocation/programming, aperture sizing helpers, AGP mode negotiation, and generic page allocation/destruction paths.
- Important symbols: global `agp_gatt_table` and `agp_memory_reserved`; memory APIs `agp_allocate_memory()`, `agp_bind_memory()`, `agp_unbind_memory()`, `agp_free_memory()`; GATT APIs `agp_generic_create_gatt_table()`, `agp_generic_insert_memory()`, `agp_generic_remove_memory()`; AGP v2/v3 mode parsers `agp_v2_parse_one()` and `agp_v3_parse_one()`.
- Dependencies: relies heavily on global `agp_bridge`, bridge driver callbacks in `struct agp_bridge_driver`, PCI config access, page/cache attribute helpers (`set_memory_uc`, `set_pages_array_uc`), and arch hooks like `map_page_into_agp()`.
- Integration role: this is the default implementation most chipset drivers plug into via `agp_bridge_driver` tables; chipset-specific files mainly override register programming and TLB flush while reusing these generic alloc/GATT/mode functions.
- Risks: many paths depend on the single global `agp_bridge` instead of the passed `bridge`, which makes multi-bridge behavior fragile; several comments note >4GB encoding is bogus; x86 vs non-x86 cache/mapping paths differ materially; error handling around partially allocated pages depends on driver callback correctness.
- Study notes: track the control flow `probe -> agp_add_bridge -> create_gatt_table/configure -> agp_enable -> alloc/bind/unbind/free`; understand `size_type` switching (`U8/U16/U32/LVL2/FIXED`) because most helpers dispatch on it.
