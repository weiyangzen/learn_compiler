# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/align4.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/align4.s`
- Purpose: Alignment under unusual subspace naming.
- Important symbols/configuration: `.space $TEXT$`, `.subspa $YABBA$`, `.subspa $MILLICODE$`, `.align 64`.
- Dependencies/integration: Exercises subspace switching followed by a large alignment.
- Risks/study notes: No payload is emitted, so any failure is in section/subspace bookkeeping or alignment acceptance.
