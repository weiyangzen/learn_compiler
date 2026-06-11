# Research: sources/binutils-gdb/gdb/guile/scm-symtab.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-symtab.c`
- Purpose: wraps source-level symbol tables (`<gdb:symtab>`) and symtab-and-line records (`<gdb:sal>`), with objfile lifetime tracking and source-location lookup.
- Important symbols: `symtab_smob` is eqable and invalidated when the objfile dies; `sal_smob` stores its own copy of `symtab_and_line` plus a backlink `symtab_scm`; `find-pc-line` maps an address to a Scheme SAL object.
- Dependencies/integration: depends on objfile-backed symtabs, blockvectors for global/static block access, and source lookup via `find_sal_for_pc`. Other files use these wrappers when symbols or values need source metadata.
- Risks: SAL validity is indirect and depends on the referenced symtab object; a SAL with no symtab is still considered valid. The SAL printer appears to label itself with `symtab_smob_name` instead of `sal_smob_name`, which is at least a diagnostic inconsistency.
- Study notes: `symtab-objfile`, `symtab-global-block`, and `symtab-static-block` are thin wrappers around compunit data; `sal-last` reports `end - 1`, making the API inclusive even though the stored GDB range end is exclusive.
