# Research: sources/bpf-next/include/linux/coreboot.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/coreboot.h`
Purpose: coreboot table data-structure definitions for framebuffer and CBMEM entries.

- Important symbols: `cb_u64` aligned type, tag constants (`CB_TAG_FRAMEBUFFER`, `LB_TAG_CBMEM_ENTRY`), entry structs (`coreboot_table_entry`, `lb_cbmem_ref`, `lb_cbmem_entry`, `lb_framebuffer`), framebuffer-orientation constants, and size-check macros `LB_FRAMEBUFFER_HAS_LFB()` / `LB_FRAMEBUFFER_HAS_ORIENTATION()`.
- Dependencies: compiler attributes, `offsetofend`, fixed-width types.
- Integration role: firmware-parsing code can interpret coreboot-provided tables without embedding raw offsets.
- Risks: structure layout and alignment are firmware ABI. The helper macros explicitly guard against older/smaller table entries lacking later fields.
- Study notes: `cb_u64` being `__aligned(4)` is ABI-significant for packed firmware data, especially on 32-bit layouts.
