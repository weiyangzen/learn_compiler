# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/za-test.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-test.S`
- Purpose: assembly stress worker for SME ZA context preservation under preemption and signal delivery.
- Important symbols: `setup_za`, `check_za`, `pattern`, signal handlers, `_start` loop with `smstart_za`.
- Dependencies: `assembler.h`, `asm-offsets.h`, `sme-inst.h`, `rdsvl`.
- Integration role: worker launched by `fp-stress`.
- Risks/study notes: validates both vector length stability and `SVCR` (`ZA=1, SM=0`); signal irritator resets ZA via `smstop; smstart_za`, ensuring signal return must restore prior contents.
