# Research: sources/binutils-gdb/gdbsupport/create-version.sh

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/create-version.sh`
Build helper that generates `version.c` from `version.in` plus `../bfd/version.h`, substituting `BFD_VERSION_DATE` and embedding `version`, `host_name`, and `target_name` globals. It is simple but ABI-relevant because it emits compiled string symbols; risk is reliance on `sed` parsing and the first line of `version.in`.
