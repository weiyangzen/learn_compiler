# Research: sources/binutils-gdb/gas/macro.c

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/macro.c`
- Purpose: full macro system for GAS, covering definition, storage, argument parsing, expansion, repeat-like forms (`IRP`/`IRPC`), and cleanup.
- Important state: global `macro_hash`, `macro_defined`, per-process `macro_number`; macros are stored as `macro_entry` plus linked `formal_entry` lists and a per-macro formal hash.
- Definition path: `macro_init`, `define_macro`, `do_formals`, `buffer_and_nest`. `buffer_and_nest` is central: it captures nested bodies until `ENDM`/`ENDR`, tracks source mapping via synthetic `.linefile`, and updates listings for `LISTING_MACEXP`.
- Expansion path: `check_macro` identifies calls; `macro_expand` binds positional/keyword args, supports MRI extensions (`\0`, `NARG`, indexed args), and `macro_expand_body` performs token substitution, local label generation via `LOCAL`, `\@` global invocation count, `\+` instance count, and alternate syntax handling.
- Dependencies: `as.h`, `safe-ctype.h`, `sb.h`, `macro.h`, string-hash helpers, expression parser, listing hooks, and source-location/error routines.
- Integration role: tightly coupled to `read.c`, which invokes `define_macro`, `check_macro`, and `expand_irp` while feeding expanded text back into input scrubbing.
- Risks/study notes: many dialect flags (`flag_mri`, `flag_macro_alternate`, `flag_m68k_mri`, `LABELS_WITHOUT_COLONS`) alter parsing rules; correctness hinges on careful `sb` index arithmetic and temporary `input_line_pointer` swapping. Memory cleanup is mostly leak-check gated, so lifecycle assumptions matter.
