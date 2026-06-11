# Research: sources/elfutils/tests/run-addrname-test.sh

Source group: `group-004724-1dc3e5df8b4b`
Grouped report: `Docs/researches/groups/group-004724-1dc3e5df8b4b_research.md`

## `sources/elfutils/tests/run-addrname-test.sh`
- Purpose: validates `addr2line` symbol-name resolution behavior, especially for symbol extents, anonymous gaps, maps/core lookups, weak/local/global conflicts, and function descriptors.
- Important symbols/configuration: calls `${abs_top_builddir}/src/addr2line` with `-f`, `-S`, `-M`, `--core`, and `-x`. Builds a synthetic `testmaps` file with `/proc/<pid>/maps`-style entries and uses many prebuilt `testfile*` fixtures.
- Coverage visible here: plain symbol lookup, offset rendering (`name+0xN`), fallback to `(.text)+offset`, selection among overlapping sized/sizeless symbols, core/vdso lookups, PPC64 `.opd` handling, and address translation through memory maps.
- Dependencies/integration role: integrates addr2line symbol lookup with ELF symbol tables, core-file mappings, and special-section handling. The commented assembly snippets explain the exact fixture layout the golden output expects.
- Risks/study notes: outputs include hardcoded source paths from build machines, so tests are path-sensitive but intentionally golden. The symbol-selection rules around zero-sized and overlapping symbols are subtle; this script is a good map of elfutils’ intended precedence rules.
