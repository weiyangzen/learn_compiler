# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/sve-test.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sve-test.S`
- Purpose: assembly stress binary for SVE or SSVE context preservation across signal delivery and scheduling.
- Important symbols: generated `setz/getz/setp/getp`, `setup_zreg`, `setup_preg`, `setup_ffr`, `check_zreg`, `check_preg`, `check_ffr`, optional `SSVE` build path.
- Dependencies: `assembler.h`, `asm-offsets.h`, `sme-inst.h`; `.arch_extension sve`.
- Integration role: used by `fp-stress` for classic SVE and streaming-SVE worker binaries.
- Risks/study notes: distinguishes SSVE with preprocessor guards, especially around FFR which does not exist in base SME; validates constant VL and, in SSVE mode, validates `SVCR`. Like other asm tests it relies on helper macros to establish current register byte lengths.
