# Research: sources/binutils-gdb/gas/app.c

Source group: `group-000171-5f0beacdfb41`
Grouped report: `Docs/researches/groups/group-000171-5f0beacdfb41_research.md`

## `sources/binutils-gdb/gas/app.c`
- Implements GAS’s assembler preprocessor/scrubber: whitespace normalization, comment stripping, quote/string handling, CPP-style `# line` translation, and a stateful stream interface via `do_scrub_chars`.
- Key symbols: `lex[256]` character classification table, `do_scrub_begin`, `do_scrub_chars`, `app_push`/`app_pop`, `scan_for_multibyte_characters`, and saved global scrubber state such as `state`, `saved_input`, `end_state`, `last_char`.
- Dependencies: `as.h` plus many target/config macros (`TC_M68K`, `TC_ARM`, `OBJ_ELF`, `DOUBLEBAR_PARALLEL`, `NO_PSEUDO_DOT`, `tc_comment_chars`, etc.); warnings flow through `as_warn`/`as_where`.
- Integration role: sits directly in the input pipeline, transforming raw source before parsing, while preserving enough state to survive chunked reads and nested `.include` processing.
- Risks: this is heavily macro-conditional and state-machine driven, so target-specific changes can easily perturb generic lexing; `.end`, `.symver`, and m68k `.mri` detection are handwritten recognizers embedded in the scrub loop; multibyte warnings are capped globally, so diagnostics intentionally degrade after repeated hits.
- Study notes: understand state numbers and transitions first; `GET`/`UNGET`/`PUT` plus `tofull`/`fromeof` labels are the control-flow backbone.
