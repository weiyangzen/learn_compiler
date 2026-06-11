# Research: sources/bpf-next/arch/arm64/include/asm/asm-prototypes.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/asm-prototypes.h`
- Purpose: provides C-visible prototypes for exported assembly symbols so modversion CRC generation works.
- Important symbols: includes common asm prototype headers plus explicit declarations for `__ashlti3`, `__ashrti3`, `__lshrti3`, and `__hwasan_tag_mismatch`. Study note: the HWASAN prototype is intentionally approximate because the real calling convention is custom.
