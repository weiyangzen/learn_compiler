# Research: sources/gcc/gcc/fortran/parse.cc

## Purpose
`parse.cc` is the main GNU Fortran parser implementation. It tokenizes statements from fixed-form and free-form source, classifies them into `gfc_statement` kinds, enforces statement-ordering rules, manages nested construct state, builds `gfc_code` trees and namespaces for program units, and hands completed units to resolution and translation.

## Important APIs/Data Structures
- Global parser state:
  - `gfc_statement_label`: current statement label being attached to the next accepted statement.
  - `gfc_state_stack`: active stack of `gfc_state_data` frames declared in `parse.h`.
  - `in_exec_part`, `last_was_use_stmt`, `in_specification_block`.
  - OpenMP/OpenACC state globals: `gfc_matching_omp_context_selector`, `gfc_in_omp_metadirective_body`, `gfc_omp_metadirective_region_count`, `gfc_omp_metadirective_region_stack`.
  - interface rollback helpers `current_interface_ptr` and `previous_interface_head`.
- Statement decoding entry points:
  - `decode_specification_statement()`
  - `decode_statement()`
  - `decode_oacc_directive()`
  - `decode_omp_directive()`
  - `decode_gcc_attribute()`
  - `next_free()`, `next_fixed()`, `next_statement()`
- Parse-tree/state helpers:
  - `push_state`, `pop_state`, `gfc_find_state`, `gfc_enclosing_unit`
  - `new_level`, `add_statement`, `undo_new_statement`
  - `accept_statement`, `reject_statement`, `check_statement_label`
  - `verify_st_order`
- Program-unit and construct parsers:
  - `parse_progunit`, `parse_module`, `parse_block_data`
  - construct-specific routines such as `parse_derived`, `parse_interface`, `parse_if_block`, `parse_select_block`, `parse_do_block`, `parse_associate`, `parse_block_construct`, `parse_change_team`, and OpenMP/OpenACC structured-block parsers.
- Top-level driver:
  - `gfc_parse_file()`

## Control Flow
- `gfc_parse_file()` is the outer orchestration point:
  - initializes source-file tracking, parser globals, the top `COMP_NONE` stack frame, and OpenMP metadirective bookkeeping;
  - installs `setjmp` recovery for unexpected EOF;
  - loops over top-level statements, dispatching to `PROGRAM`, `FUNCTION`, `SUBROUTINE`, `MODULE`, `SUBMODULE`, `BLOCK DATA`, or an implicit main program path;
  - stores completed namespaces into `gfc_global_ns_list`;
  - after parsing all units, runs resolution, OpenMP requirement aggregation, optional dumps/prototype emission, and finally translation.
- `next_statement()` is the lexical/statement boundary driver. It advances lines, skips comments and preprocessor define/undef lines, chooses `next_fixed()` or `next_free()` from `gfc_current_form`, and validates statement labels before returning a non-`ST_NONE` statement.
- `next_free()` and `next_fixed()` handle form-specific continuation, label columns, semicolon splitting, blank/comment filtering, and then delegate to `decode_statement()`.
- `decode_statement()` is the central classifier:
  - resets transient symbol/error state;
  - preserves interface-list state so failed tentative parses can be rolled back;
  - fast-paths special contexts such as deferred function characteristics;
  - handles `USE` specially to defer module loading until ordering is known;
  - attempts ambiguous matches first (`parameter`, assignments, function/subroutine forms, label-prefixed constructs);
  - finally uses first-character dispatch and dedicated matchers to classify the full statement set, including OpenMP/OpenACC and newer Fortran constructs.
- After a statement is recognized, higher-level parsers call `accept_statement()` to commit symbols and append executable `gfc_code` nodes, or `reject_statement()` / `unexpected_statement()` to roll back tentative symbol/interface/data mutations.
- Nested construct parsing is stack-based. `push_state()` records a new `gfc_state_data` frame, child routines parse until they encounter matching terminators, and `pop_state()` restores the parent context.
- `verify_st_order()` tracks specification-part versus executable-part progression, enforcing ordering rules for `USE`, `IMPORT`, implicit declarations, specification statements, OpenMP/OpenACC declarative directives, and executable statements.

## Dependencies
- Relies heavily on front-end-wide types and services from `gfortran.h`, `match.h`, and `parse.h`.
- Uses GCC tree infrastructure (`tree-core.h`, `tree.h`, `fold-const.h`, `tree-hash-traits.h`) because parse products eventually feed translation and some directive handling.
- Uses OpenMP support headers (`omp-general.h`) and many matcher helpers such as `gfc_match_*`, `gfc_use_modules`, `gfc_commit_symbols`, `gfc_resolve`, `gfc_generate_code`, `gfc_dump_module`, `gfc_dump_parse_tree`.
- Depends on global namespace/symbol machinery, module handling, diagnostic buffering, and source-locus tracking supplied elsewhere in the Fortran front end.
- Uses `setjmp`/`longjmp` for non-local recovery on unexpected EOF.

## Integration Points
- `options.cc` determines source form and many standard/diagnostic flags consumed by `next_statement()`, statement matchers, and ordering/error logic here.
- `parse.h` exports the stack model and parser globals used here and by adjacent semantic code.
- Matchers defined in other Fortran source files are plugged into `decode_statement()` and construct parsers; this file is the coordinator rather than the sole syntax implementation.
- Resolution and translation phases are invoked directly from `gfc_parse_file()`, so this file is the boundary between syntactic construction and later semantic/codegen processing.
- Module dumping, parse-tree dumping, C prototype emission, and OpenMP requirement propagation make this file a bridge to build artifacts and developer diagnostics.

## Risks
- The parser relies on extensive tentative matching plus rollback (`reject_statement`, interface restoration, symbol undo). Any missed rollback path can leak partial symbols or malformed `gfc_code` into later phases.
- `decode_statement()` is a large ambiguity-resolution hub. New syntax can easily interact badly with existing prefix-based or first-character-based dispatch, especially around declarations versus executable statements.
- Statement ordering is encoded manually in `verify_st_order()`; language evolution requires careful updates or valid programs may be rejected or invalid ones accepted.
- `setjmp`/`longjmp` EOF recovery bypasses normal structured cleanup, so new parser-owned resources must be compatible with that escape path.
- OpenMP/OpenACC support is deeply interleaved with ordinary parsing. Directive-state bugs can affect labels, nesting, declarative-vs-executable classification, and later semantic requirement masks.
- The file is large and highly central, which increases regression blast radius for even local parser edits.

## Test/Build Signals
- Build-time integration is strong: this file touches matcher APIs, namespace structures, tree generation, OpenMP enums, and dump/prototype paths, so signature drift generally fails compilation.
- Runtime validation signals include:
  - targeted syntax/ordering diagnostics from `gfc_error`, `gfc_error_now`, and `unexpected_statement`;
  - statement-label validation through `check_statement_label`;
  - EOF recovery via `unexpected_eof`;
  - parse-tree and module dumps controlled by front-end flags.
- Successful end-to-end parsing must support:
  - fixed-form and free-form lexing;
  - implicit and explicit main programs;
  - nested constructs and derived-type bodies;
  - OpenMP/OpenACC structured and declarative directives;
  - module/submodule flows and post-parse resolution/translation.
- There are no local tests in this file; useful external signals are gfortran parser regressions, module-generation tests, OpenMP/OpenACC front-end tests, and build modes that enable parse-tree or prototype dumps.
