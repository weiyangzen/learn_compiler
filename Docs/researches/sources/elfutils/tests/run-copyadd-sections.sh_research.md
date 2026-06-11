# Research: sources/elfutils/tests/run-copyadd-sections.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-copyadd-sections.sh`
Purpose: validates copying ELF files and in-place section insertion for both normal writes and mmap-backed writes. Key symbol is `test_copy_and_add()`, which runs `${abs_builddir}/elfcopy`, `${abs_builddir}/addsections`, `elfcmp`, and `readelf -S`, then checks `.extra` section counts across eight representative fixtures. Integration role is mutation correctness for different ELF classes, endianness, and ET_REL vs non-ET_REL layouts. Risk: mmap path only adds one section because of `mremap` growth limits, so coverage is intentionally narrower there.
