# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.find/plt-findfre-2.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.find/plt-findfre-2.c`
- s390x-focused PLT test covering both a single-entry PCINC FDE for `plt0` and a PCMASK FDE for repeated `pltN` entries.
- Important symbols: `PLT_SIZE`, magic CFA offsets, and use of `SFRAME_V2_S390X_CFA_OFFSET_ENCODE` to exercise s390x CFA encoding/decoding.
- Validates that one-FRE FDEs work at both start and end of covered ranges, including repeated PLT slots, and that out-of-range PLT6 fails.
- Integration role: regression coverage for two tricky corners at once: s390x ABI semantics and single-FRE repeated-block lookup.
- Risks/study notes: strong ABI-specific test; especially relevant because `sframe.c` has dedicated s390x decode logic.
