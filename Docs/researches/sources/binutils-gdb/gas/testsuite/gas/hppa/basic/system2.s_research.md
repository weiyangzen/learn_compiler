# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/system2.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/system2.s`
- Purpose: PA2.0-specific system-instruction coverage.
- Important symbols/configuration: `.LEVEL 2.0`; tests `rfi,r`, larger immediates in `ssm`/`rsm`, `mfctl,w`, and `probe`/`probei` with `,r` and `,w`.
- Dependencies/integration: Exercises PA2.0 parser branches and any widened/improved system-op encodings.
- Risks/study notes: Small file but useful for distinguishing 1.1 vs 2.0 acceptance rules.
