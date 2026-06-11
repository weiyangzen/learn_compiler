# Research: sources/bpf-next/arch/csky/lib/usercopy.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/lib/usercopy.c`
Implements `raw_copy_from_user`, `raw_copy_to_user`, and `__clear_user` in hand-written assembly with exception-table fixups and mixed word/byte copy loops. This is performance-critical and fault-sensitive plumbing under `uaccess`; risk is high because partial-copy accounting and exception fixup labels must be exact.
