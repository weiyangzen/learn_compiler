# Research: sources/binutils-gdb/gdb/syscalls/ppc-linux.xml.in

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/ppc-linux.xml.in`
This is the ungrouped PPC/Linux source template: same syscall inventory and numbering shape as the generated `.xml`, but without `groups` attributes and with the `<!DOCTYPE feature ...>` form. Important symbols are the raw `<syscall name=... number=.../>` entries, making it the minimal source representation before metadata enrichment. Its role is template/input material for later generation steps; the visible dependency is still `gdb-syscalls.dtd` and the Linux `syscall.tbl` comment. Main study note: drift between this file and `ppc-linux.xml` would be easy to miss because only metadata, not numbering, distinguishes them.
