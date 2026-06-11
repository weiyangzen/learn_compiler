# Research: sources/bpf-next/tools/objtool/arch/loongarch/include/arch/special.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/loongarch/include/arch/special.h`
- Purpose: Declares LoongArch-specific layout constants for exception tables, jump labels, and alternatives metadata.
- Important symbols: `EX_*`, `JUMP_*`, `ALT_*` offsets and entry sizes.
- Dependencies: Consumed by generic special-section parsing code.
- Integration role: Tells objtool how to interpret packed kernel metadata records in LoongArch objects.
- Risks: These are ABI-shape constants; if kernel-side structure packing changes, objtool’s alternative/jump-table handling breaks silently.
- Study notes: All values are byte offsets into metadata entries, not relocation types or instruction lengths.
