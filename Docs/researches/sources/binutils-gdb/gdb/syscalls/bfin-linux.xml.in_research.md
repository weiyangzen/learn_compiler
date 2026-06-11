# Research: sources/binutils-gdb/gdb/syscalls/bfin-linux.xml.in

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/bfin-linux.xml.in`
- Purpose: pre-default/template Blackfin syscall list used to generate the grouped XML.
- Important data: same syscall set/numbers as the final file, including Blackfin-specific calls and coverage only through `prlimit64=373`; no `groups` attributes are present.
- Dependencies/integration: directly tied to the visible `gawk` extraction recipe from Blackfin `unistd.h`, then transformed by `apply-defaults.xsl` into the shipped XML.
- Risks/study notes: because this arch uses a header scrape rather than a structured syscall table, regeneration may be more sensitive to kernel header formatting changes. For Blackfin study, compare `.xml.in` and `.xml` to separate raw ABI enumeration from GDB’s categorization layer.
