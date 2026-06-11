# Research: sources/bpf-next/arch/sparc/include/uapi/asm/siginfo.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/siginfo.h`
Purpose: SPARC siginfo customization layer. Important symbols: `__ARCH_SI_BAND_T int` for 64-bit and `SI_NOINFO`. Integration/risk/study: otherwise delegates to generic siginfo, so the main ABI point is `si_band` typing.
