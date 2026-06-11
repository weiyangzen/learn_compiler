# Research: sources/bpf-next/security/selinux/ss/ebitmap.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/ebitmap.c`
Purpose: implements SELinux extensible bitmaps, used for sets like categories, types, roles, and classes.

Important symbols/configuration: node-based sparse bitmap representation with copy, equality, intersection, containment, get/set, destroy, binary read/write, and hashing; optional NetLabel import/export converts between ebitmap and NetLabel category maps; slab cache created in `ebitmap_cache_init()`.

Dependencies/integration: depends on `ebitmap.h`, policy-file I/O helpers, jhash, and optionally NetLabel; this is foundational for MLS categories and many policy symbol sets.

Risks/study notes: `ebitmap_set_bit()` can delete empty nodes and adjust `highbit`, so callers must not retain node pointers across mutation; parsing validates alignment/order/non-empty maps and tears down the whole bitmap on error; import/export errors are normalized to `-ENOMEM` in several paths.
