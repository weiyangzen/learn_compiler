# Research: sources/bpf-next/arch/powerpc/include/asm/asm-offsets.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/asm-offsets.h`
Purpose: Public wrapper for generated PowerPC asm offsets.

Important symbols/configuration: Sole include of `<generated/asm-offsets.h>`.

Dependencies: Build must generate that header.

Integration role: Stable include point for C/assembly consumers that need structure offsets/constants emitted by the build.

Risks: Pure include shim; failures reflect generation issues elsewhere.

Study notes: No local logic.
