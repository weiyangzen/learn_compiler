# Research: sources/bpf-next/arch/arm64/include/asm/asm-offsets.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/asm-offsets.h`
- Purpose: simple indirection to generated assembly offsets.
- Important dependency: includes `<generated/asm-offsets.h>`. Study note: this is a stable include point for assembly sources that should not know the generated path directly.
