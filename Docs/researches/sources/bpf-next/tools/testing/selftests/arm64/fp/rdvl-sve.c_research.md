# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl-sve.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl-sve.c`
- Purpose: tiny helper binary that prints the current SVE vector length.
- Important symbols: `main()`, `rdvl_sve()`.
- Dependencies: `rdvl.h` / `rdvl.S`.
- Integration role: child probe executable for SVE default-VL inheritance tests.
- Risks/study notes: same role as `rdvl-sme.c`, but for SVE.
