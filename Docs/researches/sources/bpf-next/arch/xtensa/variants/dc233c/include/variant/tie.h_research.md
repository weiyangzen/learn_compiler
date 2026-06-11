# Research: sources/bpf-next/arch/xtensa/variants/dc233c/include/variant/tie.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/dc233c/include/variant/tie.h`
- Purpose: `dc233c` save-area metadata.
- Important symbols/config: one zero-sized `XTIOP` coprocessor slot; `32`-byte NCP state with 8 registers (`threadptr`, `acclo`, `acchi`, `m0..m3`, `scompare1`); total save area `32`.
- Integration role: authoritative register list for debugger/save-area tooling.
- Study note: no boolean register here either, despite otherwise modern header style.
