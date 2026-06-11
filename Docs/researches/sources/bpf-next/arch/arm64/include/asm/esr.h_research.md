# Research: sources/bpf-next/arch/arm64/include/asm/esr.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/esr.h`
Purpose: exhaustive ESR/ISS/ISS2 definitions and helper predicates for arm64 exceptions. Key symbols: `ESR_ELx_EC_*`, fault status code macros, system-instruction decoding helpers, `esr_is_data_abort()`, `esr_is_cfi_brk()`, `esr_fsc_is_*()`. Depends on memory/sysreg/type macros and BRK immediate encodings; integrates with exception handlers, emulation, diagnostics, and sanitizers. Risks/study: this file is the decoder map for exception handling, and many helpers rely on exact bitfield interpretation.
