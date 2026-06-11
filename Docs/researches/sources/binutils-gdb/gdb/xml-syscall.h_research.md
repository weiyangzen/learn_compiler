# Research: sources/binutils-gdb/gdb/xml-syscall.h

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xml-syscall.h`
- Purpose: public syscall-XML lookup API.
- Important symbols: `set_xml_syscall_file_name`, `get_syscall_by_number`, `get_syscalls_by_name`, `get_syscall_names`, `get_syscalls_by_group`, `get_syscall_group_names`.
- Dependencies/integration: intended for architecture code that wants symbolic syscall display/validation.
- Risks: callers must set the XML file name first or lookups degrade to warnings/empty data.
- Study notes: pure API surface.
