# Research: sources/bpf-next/tools/include/vdso/bits.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/vdso/bits.h`
- Purpose: small VDSO-side bit helper macros.
- Important symbols: `BIT(nr)`, `BIT_ULL(nr)`.
- Dependencies: `<vdso/const.h>` for `UL/ULL`.
- Integration role: lightweight constant-generation utility for VDSO code that cannot depend on the full kernel macro stack.
- Risks: shift width correctness depends on using the right macro variant.
- Study notes: intentionally minimal wrapper to avoid pulling larger headers into VDSO builds.
