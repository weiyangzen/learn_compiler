# Research: sources/bpf-next/drivers/char/agp/ati-agp.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/ati-agp.c`
- Purpose: ATI integrated-graphics AGP/GART driver for RS100/RS200/RS250/RS300/RS350 families.
- Important symbols: ATI register offsets, two-level GATT page allocation (`struct ati_page_map`, `ati_generic_private`), `is_r200()` family split, fetch/configure/cleanup/TLB flush, custom insert/remove and GATT create/free, PCI probe/remove.
- Dependencies: PCI MMIO/config programming, memory attribute changes, `map_page_into_agp()` / `unmap_page_from_agp()`, AGP backend helpers.
- Integration role: provides chipset-specific GART programming while reusing the shared AGP memory-management contract.
- Risks: split register layouts between RS100-style and RS300-style chips; page mapping into AGP space must succeed for each allocated GATT page; cleanup and posting reads are hardware-ordering sensitive.
- Study notes: structure is similar to `amd-k7-agp.c`, but ATI uses explicit page mapping helpers and family-specific aperture registers.
