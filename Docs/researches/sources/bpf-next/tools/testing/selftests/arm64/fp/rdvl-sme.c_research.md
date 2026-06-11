# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl-sme.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl-sme.c`
- Purpose: tiny helper binary that prints the current SME vector length via inline assembly wrapper.
- Important symbols: `main()`, `rdvl_sme()`.
- Dependencies: `rdvl.h` / `rdvl.S`.
- Integration role: used by `vec-syscfg.c` to inspect child default SME VL after exec.
- Risks/study notes: intentionally minimal; output format is a single integer plus newline.
