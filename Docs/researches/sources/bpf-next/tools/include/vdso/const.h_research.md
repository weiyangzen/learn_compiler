# Research: sources/bpf-next/tools/include/vdso/const.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/vdso/const.h`
- Purpose: VDSO constant wrappers exposing unsigned literal macros.
- Important symbols: `UL(x)`, `ULL(x)` mapping to `_UL/_ULL`.
- Dependencies: `<uapi/linux/const.h>`.
- Integration role: bridges generic UAPI constant helpers into VDSO-local include namespace.
- Risks: no logic here; correctness depends on upstream `const.h`.
- Study notes: read as part of the tiny VDSO portability layer.
