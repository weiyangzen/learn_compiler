# Research: sources/bpf-next/arch/xtensa/variants/de212/include/variant/tie.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/de212/include/variant/tie.h`
- Purpose: save-area metadata for `de212`.
- Important symbols/config: no coprocessors at all; NCP save area is `28` bytes over 7 entries (`acclo`, `acchi`, `scompare1`, `m0..m3`); total rounded save area `32`.
- Integration role: defines the serialized optional-state footprint for low-level save/restore.
- Study note: this is the leanest save-state model in the provided set aside from `fsf`.
