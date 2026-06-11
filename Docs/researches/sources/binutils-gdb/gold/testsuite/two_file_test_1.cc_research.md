# Research: sources/binutils-gdb/gold/testsuite/two_file_test_1.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_1.cc`
- Purpose: first half of the main two-file integration test, covering code/data/common references, offset references, function pointers, address equality, constant merging, and string-array/code-returned strings.
- Symbols/config: tests `t1..t18` except providers, globals `p6..p9`, `pfn`, `f11a`. Integration: consumer side of nearly every cross-file relocation pattern. Risk/study: broad coverage makes this a key regression source; note `t14/t15` exist but are not called by `two_file_test_main.cc` in the visible prompt.
