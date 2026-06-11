# Research: sources/elfutils/tests/run-prelink-addr-test.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-prelink-addr-test.sh`
Purpose: extensive regression suite for `addr2line` against prelinked executables/shared objects, stripped binaries, shifted mappings, and missing section headers/debug links.

Important symbols/configuration: synthetic `/proc/<pid>/maps`-style tempfiles (`testmaps52-32`, etc.); tests cover `-S -M` map-based lookup and normal `-e` lookup. Comments explain how prelink and stripping altered each fixture.

Dependencies/integration: depends on `src/addr2line`, many prebuilt `.so`/`.debug`/prelink fixtures, symlinked debug files, and shell file generation. Integration role is crucial DWFL mapping correctness under prelink-induced address skew.

Risks/study notes: very ABI/tooling relevant and brittle to symbolization formatting. Key edge cases are REL vs RELA adjustments, missing section headers with PT_DYNAMIC fallback, and section shuffling where `.text` remains stable.
