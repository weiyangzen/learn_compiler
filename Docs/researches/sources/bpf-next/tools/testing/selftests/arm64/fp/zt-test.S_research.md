# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/zt-test.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/zt-test.S`
- Purpose: assembly stress worker for ZT0 context preservation.
- Important symbols: `setup_zt`, `check_zt`, `pattern`, `smstart_za`, signal handlers.
- Dependencies: `assembler.h`, `asm-offsets.h`, `sme-inst.h`.
- Integration role: launched by `fp-stress` when SME2 is present.
- Risks/study notes: relies on ZA-enabled, non-streaming SME state (`SVCR` check expects `ZA=1, SM=0`); irritator resets ZT indirectly by stopping/restarting ZA.
