# Research: sources/bpf-next/include/asm-generic/asm-offsets.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/asm-offsets.h`
- Purpose: trivial forwarding include to generated assembler offset definitions.
- Important symbols: includes `<generated/asm-offsets.h>`.
- Dependencies/integration: build-generated output is required; this is part of the asm/C interface layer.
- Risks/study notes: if generated offsets are missing or stale, low-level assembly/C ABI glue breaks.
