# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_mips_check.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_mips_check.h`
- Purpose: compile-time layout verification for the MIPS-visible structs defined in `pvr_rogue_mips.h`.
- Important symbols: `static_assert()` checks for every field offset and total size of `rogue_mips_tlb_entry`, `rogue_mips_remap_entry`, and `rogue_mips_state`.
- Dependencies: `linux/build_bug.h`; relies on struct definitions already being visible before inclusion.
- Integration role: hardens the host/firmware binary contract so C layout drift fails the build instead of corrupting firmware crash/state parsing.
- Risks: any struct edit requires synchronized assert updates; the header assumes compiler packing/alignment stay conventional for these types.
- Study notes: `remap` starting at offset 300 and total `rogue_mips_state` size 684 are key fixed ABI values.
