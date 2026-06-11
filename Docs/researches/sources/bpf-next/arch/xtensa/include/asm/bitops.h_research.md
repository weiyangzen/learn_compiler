# Research: sources/bpf-next/arch/xtensa/include/asm/bitops.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/bitops.h`
Purpose: bit operations with Xtensa hardware acceleration where available.
Key pieces: local bit-scan helpers using `nsau`; atomic `set/clear/change/test_and_*_bit` implemented via exclusive ops or `S32C1I`, else generic fallback.
Integration/risk/study: similar tiered hardware strategy as `atomic.h`; endian-neutral bit extraction and generic fallback boundaries are the main reading points.
