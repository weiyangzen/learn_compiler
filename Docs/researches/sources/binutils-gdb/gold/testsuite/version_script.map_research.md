# Research: sources/binutils-gdb/gold/testsuite/version_script.map

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/version_script.map`
- Purpose: version script used by matching tests; defines version nodes `V1` and `V2` with `global`/`local` patterns, C++ signature matching, globs, and inheritance.
- Symbols/config: quoted C++ names, namespace patterns, wildcard locals like `*foo*`, local `_ [^A-Z]*`, `V2 ... } V1;`. Integration: central configuration artifact for `ver_matching_def.cc`. Risk/study: useful study file for gold’s pattern parser edge cases.
