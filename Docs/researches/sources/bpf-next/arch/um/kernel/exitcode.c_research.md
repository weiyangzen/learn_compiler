# Research: sources/bpf-next/arch/um/kernel/exitcode.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/exitcode.c`
- Purpose: exposes a writable `/proc/exitcode` controlling UML’s exit status.
- Important symbols: global `uml_exitcode`, proc show/open/write handlers, `make_proc_exitcode()`.
- Dependencies/integration: consumed by users wanting to control final exit status from inside UML.
- Risks/study notes: write parsing accepts simple numeric input and updates a global without locking, relying on atomic int access semantics for readers/writers.
