# Research: sources/binutils-gdb/gold/testsuite/ver_matching_def.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_matching_def.cc`
- Purpose: dense symbol-definition fixture for version-script pattern matching.
- Symbols/config: global/local C and C++ symbols across namespaces, overloads, variables, and explicit `.symver` override for `blaza2@@V2`. Integration: linked with `version_script.map` then inspected by `ver_matching_test.sh`. Risk/study: symbol names are chosen to stress globbing, quoted C++ signatures, namespace patterns, and script-local exclusions.
