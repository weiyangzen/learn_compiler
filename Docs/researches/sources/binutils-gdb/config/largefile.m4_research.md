# Research: sources/binutils-gdb/config/largefile.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/largefile.m4`
Purpose: wrap `AC_SYS_LARGEFILE` with a Solaris-specific exception to keep BFD/GDB/plugin builds consistent.

Important symbols/configuration: `ACX_LARGEFILE`; requires canonical host/target and `AC_PLUGINS`, may set `enable_largefile`, `plugins=no`, `LARGEFILE_CPPFLAGS=-U_FILE_OFFSET_BITS`. Dependencies: Solaris native 32-bit host cases, presence of in-tree `gdb`, `enable_gdb`, procfs header compatibility. Integration role: enforces a tree-wide large-file decision so sibling directories agree on file-structure ABI. Risks/study notes: explicitly trades off large-file support against procfs-based gdb support on older Solaris; plugin support may be force-disabled as a side effect.
