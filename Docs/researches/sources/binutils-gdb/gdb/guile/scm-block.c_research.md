# Research: sources/binutils-gdb/gdb/guile/scm-block.c

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/guile/scm-block.c`
- Purpose: exposes lexical blocks and block-symbol iteration to Guile, with invalidation when backing objfiles disappear.
- Important symbols: `block_smob` wraps `const struct block *` plus `objfile *`; `block_syms_progress_smob` stores `block_iterator` state for iterators; objfile-keyed cache `bkscm_objfile_data_key`; constructors/converters `bkscm_scm_from_block`, `bkscm_scm_to_block`; validity checks `bkscm_is_valid`; Scheme APIs for block properties (`block-start`, `block-end`, `block-function`, `block-superblock`, `block-global-block`, `block-static-block`, predicates), eager symbol listing `block-symbols`, iterator creation `make-block-symbols-iterator`, and address lookup `lookup-block`.
- Dependencies: `block`, `dictionary`, `objfiles`, `symtab`, source lookup (`find_compunit_symtab_for_pc`, `block_for_pc`), and Guile iterator/smob helpers.
- Integration role: gives Guile scripts structured access to lexical scopes and symbol dictionaries while preserving object identity (`eq?`) and handling objfile lifetime correctly.
- Risks: block validity is external and can disappear when objfiles are freed, so every path must guard against stale objects. Iterator progress objects also depend on the wrapped block staying valid across iteration.
- Study notes: this file is a good example of the Guile wrapper pattern for transient GDB objects: cache by underlying pointer, invalidate on objfile teardown, and surface both list-style and iterator-style traversal APIs.
