# Research: sources/bpf-next/security/selinux/ss/symtab.c

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/symtab.c`
Purpose: thin wrapper around the generic `hashtab` for SELinux symbol tables keyed by strings.

Important symbols/configuration: `symhash()` implements djb2a hashing; `symcmp()` uses `strcmp`; `symtab_init()`, `symtab_insert()`, and `symtab_search()` expose the API.

Dependencies: `hashtab` plus kernel string/errno helpers.

Integration role: foundational utility used throughout `policydb.c` for classes, roles, types, users, booleans, levels, categories, and per-class/common permissions.

Risks: no ownership or duplicate-resolution logic lives here; callers must manage allocation/freeing and error cleanup. Hash and comparison are case-sensitive raw string operations.

Study notes: simple file, but central to understanding how symbolic names become typed data everywhere else.
