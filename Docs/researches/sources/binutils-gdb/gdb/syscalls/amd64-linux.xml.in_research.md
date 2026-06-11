# Research: sources/binutils-gdb/gdb/syscalls/amd64-linux.xml.in

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/amd64-linux.xml.in`
- Purpose: preprocessed/template version of the AMD64 syscall table, carrying names and numbers without semantic groups.
- Important data: mirrors the final XML’s syscall coverage and sparse numbering, including architecture-specific `uretprobe=335` and the modern `424-466` range.
- Dependencies/integration: the source comment pins provenance to Linux `syscall_64.tbl`. The generation pipeline adds `groups` and normalizes the top-level declaration into the shipped XML.
- Risks/study notes: because `.xml.in` lacks groups, downstream behavior that depends on syscall categories cannot be audited from this file alone. Use it to validate numbering/source provenance; use the generated `.xml` to validate GDB classification output.
