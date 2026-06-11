# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl.S`
- Purpose: assembly implementations of `rdvl_sve()` and `rdvl_sme()`.
- Important symbols: exported `rdvl_sve`, `rdvl_sme`; uses `rdvl` and macro `rdsvl`.
- Dependencies: `sme-inst.h` for `rdsvl`; `.arch_extension sve`; includes BTI-compatible `hint 34`.
- Integration role: shared low-level primitive for tests that need the actual active vector length rather than `prctl()`’s reported value.
- Risks/study notes: very good ABI reference for the difference between SVE and SME vector-length reads.
