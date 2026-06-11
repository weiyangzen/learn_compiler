# Research: sources/bpf-next/security/selinux/ss/symtab.h

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/symtab.h`
Purpose: declaration of the string-keyed SELinux symbol table abstraction.

Important symbols/configuration: `struct symtab` combines a `hashtab` with `nprim`, the count of primary names. Declares `symtab_init`, `symtab_insert`, `symtab_search`.

Dependencies: `hashtab.h`.

Integration role: `nprim` is heavily used by `policydb.c` to size reverse-index arrays and validate policy ID ranges.

Risks: `nprim` is semantic, not derived automatically from table occupancy; callers can populate aliases or synthetic entries separately.

Study notes: the distinction between hashtable entry count and `nprim` matters for symbols like types, levels, and categories where aliases/non-primary entries exist.
