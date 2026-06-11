# Research: sources/bpf-next/tools/arch/arm64/include/asm/esr.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/asm/esr.h`
- Purpose: defines arm64 ESR/exception syndrome class and ISS/ISS2 decoding constants for traps, aborts, sysreg accesses, MOPS/SME, breakpoints, and related exception metadata.
- Important symbols and deps: `ESR_ELx_EC_*`, `ESR_ELx_ISS*`, fault-status helpers, `esr_sys64_to_sysreg()`, `esr_cp15_to_sysreg()`, and inline classifiers like `esr_is_data_abort()` and `esr_fsc_is_translation_fault()`. It depends on [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h) and non-assembler types.
- Integration/risk/study notes: this header is ABI-critical for trap decoding in tooling and virtualization paths. Risk is mainly silent misdecode when new architectural classes arrive or when callers confuse ISS vs ISS2 handling.
