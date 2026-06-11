# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_amd.c

Source group: `group-002340-cb101b02f60e`
Grouped report: `Docs/researches/groups/group-002340-cb101b02f60e_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_amd.c`
- Purpose: tiny manufacturer hook file for AMD/Spansion NANDs; it patches generic ID decoding and default bad-block-marker policy.
- Important symbols/configuration: `amd_nand_decode_id()`, `amd_nand_init()`, and exported `amd_nand_manuf_ops`.
- Dependencies: NAND core manufacturer framework plus `nand_decode_ext_id()`, `nanddev_get_memorg()`, and `nand_is_slc()`.
- Integration role: after generic extended-ID decode, it applies a Spansion-specific 5-byte-ID heuristic to override eraseblock geometry on some 512-byte-page ORNAND parts, then marks SLC parts as having BBMs potentially on first, second, or last page of an eraseblock.
- Risks: the ID override is narrow and pattern-based; it only triggers on a specific repeating-byte layout, so support for unusual legacy parts depends on this heuristic matching exactly.
- Study notes: this file is not a controller driver. It is a manufacturer quirk layer that changes how the generic NAND core interprets chip identity and bad-block scanning rules.
