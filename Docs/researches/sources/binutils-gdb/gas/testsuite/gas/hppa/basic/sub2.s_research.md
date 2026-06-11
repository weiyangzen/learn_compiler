# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sub2.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sub2.s`
- Purpose: PA2.0 extension coverage for `sub` forms using `*`, `db`, `tc`, and `tsv` completers, plus a targeted regression noted as PR gas/11395.
- Important symbols/configuration: `.LEVEL 2.0`; tests `sub,*...`, `sub,db,*...`, `sub,tc,*...`, and unconditional `sub` / `sub,db` on `%r1,%r1,%r1`.
- Dependencies/integration: Validates PA2.0-only parse/encoding paths in the HPPA backend.
- Risks/study notes: Focus is mostly on completer syntax, not arithmetic behavior; the PR block suggests prior width/encoding confusion between 32-bit and 64-bit unconditional `sub`.
