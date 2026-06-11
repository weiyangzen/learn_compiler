# Research: sources/binutils-gdb/gdb/features/s390-linux32v1.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-linux32v1.c`
Generated 31-bit ESA/390 Linux description with `last_break` added. It is the same as the baseline plus a non-save/restore `code_ptr` pseudo-register at regnum 52. Integration role is a versioned target layout tracking newer kernel/debugger metadata exposure. Risk: version naming is external to the file; consumers must select the right description rather than guessing based on architecture alone.
