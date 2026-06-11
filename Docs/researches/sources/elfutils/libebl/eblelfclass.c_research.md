# Research: sources/elfutils/libebl/eblelfclass.c

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libebl/eblelfclass.c`
Returns `ebl->class`. It is a trivial accessor used by unwind/sample code that needs to know ELFCLASS32 vs ELFCLASS64 without reopening headers.
