# Research: sources/elfutils/tests/test-copymany-subr.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/test-copymany-subr.sh`
Purpose: shared helper for tests that copy ELF files and then add tens of thousands of sections. Important symbols are `test_copy_and_add`, `elfcopy`/`elfcopy --mmap`, `addsections 32768`, and the `.extra` section-count check accepting either `32768` or `65536` because the add step may be run twice in surrounding subtests. Integration role is extended-section stress for copying and non-mmap mutation paths; risk is reliance on a line-count heuristic from `readelf -S` instead of deeper semantic validation.
