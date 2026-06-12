# Research: sources/gcc/gcc/fortran/parse.h

## Purpose
`parse.h` is the public parser-state interface for the GNU Fortran front end. It defines the compiler’s parse-context stack model, exposes the current compilation-state global, and declares helper APIs used by parser-adjacent code to reason about nesting, statement rendering, enum parsing, and OpenMP/OpenACC context.

## Important APIs/Data Structures
- `enum gfc_compile_state`: canonical set of parser nesting states, covering top-level program units, derived-type subcontexts, executable constructs, OpenMP structured regions, OpenMP metadirective modes, and coarray `CHANGE TEAM`.
- `typedef struct gfc_state_data`:
  - `state`: active `gfc_compile_state`.
  - `sym`: symbol/block name associated with the level.
  - `do_variable`: active iterator for `DO` tracking.
  - `construct`: `gfc_code` node for the enclosing construct statement.
  - `head`, `tail`: linked-list boundaries for statements accumulated in the current level.
  - `previous`: parent stack frame.
  - `ext`: union for state-specific payloads, currently `end_do_label` or OpenACC declare clauses.
- `extern gfc_state_data *gfc_state_stack`: global head of the parser stack.
- Macros:
  - `gfc_current_block()`
  - `gfc_current_state()`
  - `gfc_comp_struct(s)` for derived-structure-like states.
- Declared parser helpers:
  - `gfc_check_do_variable`
  - `gfc_find_state`
  - `gfc_enclosing_unit`
  - `gfc_ascii_statement`
  - `gfc_omp_end_stmt`
  - enum-matching helpers `gfc_match_enum`, `gfc_match_enumerator_def`, `gfc_free_enum_history`
  - prefix matcher `gfc_match_prefix`
  - region classifier `is_oacc`
- Declared globals for parsing mode:
  - `gfc_matching_function`
  - `gfc_matching_omp_context_selector`
  - `gfc_in_omp_metadirective_body`
  - `gfc_omp_metadirective_region_count`
  - `gfc_omp_metadirective_region_stack`

## Control Flow
- This header does not execute control flow itself; instead it defines the state model that `parse.cc` drives.
- Typical parser flow is:
  - push a `gfc_state_data` frame for a new construct or program unit;
  - append `gfc_code` nodes through the frame’s `head`/`tail` pointers;
  - consult `gfc_current_state()` / `gfc_current_block()` to gate statement matching and ordering;
  - pop back to `previous` when the construct closes.
- OpenMP/OpenACC-specific booleans and the metadirective region stack allow statement decoding and later semantic logic to know whether parsing is happening inside special directive contexts.

## Dependencies
- Depends on vector support from `vec.h` for `gfc_omp_metadirective_region_stack`.
- Relies on front-end types declared elsewhere, especially `gfc_symbol`, `gfc_symtree`, `gfc_code`, `gfc_st_label`, `gfc_oacc_declare`, `gfc_statement`, `gfc_typespec`, and `match`.
- Its macros and declarations assume parser-global state provided by `parse.cc` and broader front-end globals from `gfortran.h`.

## Integration Points
- `parse.cc` is the primary implementation consumer and provider: it defines `gfc_state_stack`, the parser-mode globals, and most declared functions.
- Matchers, semantic checks, and directive-handling code across the Fortran front end include this header to inspect nesting and classify statements.
- OpenMP/OpenACC parsing depends on the state enum including structured-block and metadirective variants; downstream semantic code can branch on the same shared states.
- Because `gfc_state_data` holds `gfc_code` list boundaries, this header indirectly shapes how parse trees are assembled before resolution and translation.

## Risks
- The enum is an ABI-like coordination point inside the front end. Adding or reordering states without updating parser logic, ordering checks, or directive handlers can create latent control-flow bugs.
- `gfc_state_data::ext` is a tagged union without explicit runtime tagging beyond `state`; misuse across states would be easy if future code forgets the implied ownership rules.
- Macros like `gfc_current_block()` assume `gfc_state_stack` is non-null and correctly initialized, so callers depend on disciplined parser setup.
- The exported OpenMP/OpenACC globals widen coupling: changes to metadirective behavior must keep parser, matcher, and semantic consumers aligned.

## Test/Build Signals
- Build failures are likely if parser internals drift, because this header sits on widely shared types and declarations.
- The presence of specialized states for OpenMP/OpenACC, `DO CONCURRENT`, and `CHANGE TEAM` indicates regression sensitivity around newer Fortran and directive constructs.
- There are no tests in the header itself; validation comes indirectly from parser/regression coverage that exercises state transitions, statement rendering, and nested construct handling.
