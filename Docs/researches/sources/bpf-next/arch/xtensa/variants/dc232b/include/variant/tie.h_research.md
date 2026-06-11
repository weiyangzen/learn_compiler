# Research: sources/bpf-next/arch/xtensa/variants/dc232b/include/variant/tie.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/dc232b/include/variant/tie.h`
- Purpose: save-area metadata for `dc232b`.
- Important symbols/config: one nominal coprocessor `XTIOP` with zero save area; NCP state is `32` bytes across 8 entries (`acclo`, `acchi`, `m0..m3`, `scompare1`, `threadptr`); total save area also `32`.
- Integration role: defines the exact serialized layout expected by `tie-asm.h`.
- Study note: register order differs slightly from some newer variants but contents are equivalent except for missing `br`.
