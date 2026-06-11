# Research: sources/bpf-next/arch/alpha/include/uapi/asm/fpu.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/fpu.h`
Purpose: UAPI FPCR bit definitions and software IEEE-state encoding/conversion helpers. Key symbols: `FPCR_*`, `IEEE_TRAP_ENABLE_*`, `IEEE_STATUS_*`, `ieee_swcr_to_fpcr()`, `ieee_fpcr_to_swcr()`. Role: user/kernel shared ABI for floating-point control and exception state. Risks/study: software and hardware bit layouts intentionally differ; conversion helpers are essential.
