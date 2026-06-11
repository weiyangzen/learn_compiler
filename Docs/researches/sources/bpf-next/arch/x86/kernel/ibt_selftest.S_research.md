# Research: sources/bpf-next/arch/x86/kernel/ibt_selftest.S

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/ibt_selftest.S`
- Purpose: minimal IBT/selftest assembly used to deliberately branch to a no-ENDBR target and exercise control-protection handling.
- Symbols: `ibt_selftest_noendbr` is marked `ANNOTATE_NOENDBR`; `ibt_selftest` loads its address into `%rax` and jumps indirectly.
- Integration role: a targeted low-level test artifact for CET/IBT enforcement paths.
- Study note: the comment notes the `#CP` handler sets `%ax` to 0, implying callers/handlers use register state to verify the expected fault path.
