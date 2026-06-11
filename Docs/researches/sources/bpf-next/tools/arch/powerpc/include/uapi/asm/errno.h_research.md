# Research: sources/bpf-next/tools/arch/powerpc/include/uapi/asm/errno.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/powerpc/include/uapi/asm/errno.h`
- Purpose: powerpc errno wrapper with one overridden alias/value.
- Important symbols and deps: includes generic errno, undefines and redefines `EDEADLOCK` to `58`.
- Integration/risk/study notes: this is a small compatibility override; consumers must not assume `EDEADLOCK == EDEADLK`.
