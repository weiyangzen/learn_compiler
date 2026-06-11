# Research: sources/bpf-next/tools/testing/selftests/net/ynl.mk

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ynl.mk`
- Purpose: makefile fragment for selftests that need generated YNL netlink client code and `libynl.a`.
- Important symbols/config: `YNL_GENS`, `YNL_GEN_PROGS`, `YNL_GEN_FILES`, `YNL_OUTPUTS`, `YNL_SPECS`, `YNL_GENS_HASH`.
- Dependencies/integration: invokes `tools/net/ynl` build, adds include paths for generated headers, and copies `libynl.a` into `$(OUTPUT)`.
- Risks/study notes: the hash file trick only tracks the contents of `YNL_GENS`; broader generator/library changes are caught through normal prerequisites, not the hash.
