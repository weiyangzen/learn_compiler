# Research: sources/gcc/gcc/algol68/a68-parser.cc

## Purpose
This file is the central parser/runtime support unit for the Algol 68 front end. It owns parser-global state, drives the full front-end parse pipeline, allocates core parse/symbol/mode objects, and provides common tree and string utilities used across parser stages.

## Important APIs/data structures
- `PARSER_T a68_parser_state`: parser-global state instance.
- `a68_parser(const char *filename)`: top-level compile/parse driver.
- Allocation helpers: `a68_new_node_info`, `a68_new_genie_info`, `a68_new_node`, `a68_some_node`, `a68_new_symbol_table`, `a68_new_moid`, `a68_new_pack`, `a68_new_tag`.
- Tree/query helpers: `a68_count_operands`, `a68_count_formal_bounds`, `a68_count_pictures`, `a68_is_semicolon_less`, `a68_is_formal_bounds`, `a68_is_unit_terminator`, `a68_is_loop_keyword`, `a68_is_new_lexical_level`, `a68_whether`, `a68_is_one_of`, `a68_make_sub`.
- Utility helpers: `a68_bufcat`, `a68_bufcpy`, `a68_new_string`, `a68_attribute_name`, `a68_get_node_location`, `a68_get_line_location`.
- Core structures created here are `NODE_T`, `NODE_INFO_T`, `GINFO_T`, `TABLE_T`, `MOID_T`, `PACK_T`, and `TAG_T`.

## Control flow
- `a68_parser` initializes global parser/job state, token tables, and the special error tag.
- It runs the front-end in ordered phases: lexical analysis, postulate/special-mode initialization, pragmat handling, parenthesis checking, top-down parsing, standard environment creation, preliminary symbol-table setup, bottom-up parsing, VICTAL checking, final symbol-table setup, moid collection, tax collection, goto-less-jump rearrangement, mode checking, coercion insertion, unused/jump analysis, scope checking, serial dynamic stack allocation analysis, and final renumbering.
- Every phase is guarded by `ERROR_COUNT(&A68_JOB) == 0`, so the driver stops progressing after the first failing stage group.
- Object allocator helpers produce zeroed/initialized records and set cross-cutting defaults like `PORTABLE`, `PUBLICIZED`, `PRIMAL_SCOPE`, and tag numbering.
- Utility routines such as `tie_label_to_serial` and `tie_label_to_unit` prepare label metadata for the scope checker late in the pipeline.

## Dependencies
- Includes GCC internals such as `diagnostic.h`, `tree.h`, and uses GGC allocators and line-map APIs.
- Includes `a68.h` for all shared declarations and later-phase APIs defined in other units.
- Calls into nearly every parser subsystem: scanner, keyword setup, top-down and bottom-up parsers, prelude builder, moid construction, tax collection, VICTAL checker, mode checker, coercion inserter, scope checker, DSA analysis, and pragmat handling.

## Integration points
- This is the integration hub for the entire Algol 68 front end; other parser units are effectively subphases invoked from here.
- The allocation helpers define the default invariants consumed everywhere else, so changes here affect all later passes.
- `a68_get_node_location` and `a68_get_line_location` bridge front-end line information to GCC diagnostic locations.
- The attribute-name table built from `a68-parser-attrs.def` is the canonical mapping used in diagnostics and pretty-printing.

## Risks
- The phase ordering is critical. Reordering even small steps, such as tax collection vs moid creation or label tying vs scope checking, is likely to break latent assumptions.
- The driver uses global mutable state throughout `A68` and `A68_PARSER`, so reentrancy and concurrency are not supported.
- Default initialization choices in allocators are semantic, not cosmetic; for example `PUBLICIZED(z) = true /* XXX */` in `a68_new_tag` is suspicious and may mask missing explicit setup.
- Some helpers are shared by many passes (`a68_make_sub`, `a68_whether`, `a68_is_new_lexical_level`), making regressions high-impact.

## Test/build signals
- This file exports a large fraction of the public parser API through `a68.h`, so successful compilation of the front end depends on it.
- The phase driver contains numerous commented debug dump hooks, indicating it is the main place to instrument parsing failures.
- Useful verification signals are end-to-end parsing of valid and invalid programs, stable node renumbering, correct location mapping in diagnostics, and successful progress through all guarded phases without early error counts.
