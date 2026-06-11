# Research: sources/bpf-next/include/asm-generic/bitops/__fls.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/__fls.h`
- Purpose: portable implementation of “find last set bit” index in an unsigned long.
- Important symbols: `generic___fls()` and default `__fls` alias.
- Dependencies/integration: width-aware via `BITS_PER_LONG`; overrideable by architectures.
- Risks/study notes: also undefined for zero input. It works by left-shifting toward the MSB boundary rather than masking down from the LSB side.
