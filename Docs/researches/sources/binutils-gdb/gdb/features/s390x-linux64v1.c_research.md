# Research: sources/binutils-gdb/gdb/features/s390x-linux64v1.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-linux64v1.c`
Generated `v1` S/390x Linux description adding `last_break` to the baseline. Core and FPR state are unchanged; only the Linux pseudo-register block grows. Integration role is a versioned step in Linux-specific metadata support. Risk: version suffixes matter because regnums after the Linux block change in extension-bearing variants.
