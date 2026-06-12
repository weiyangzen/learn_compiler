# Research: sources/gcc/gcc/fortran/primary.cc

## Purpose

`primary.cc` implements a large share of gfortran's primary-expression parsing logic. It is responsible for recognizing literal constants, string and substring syntax, complex constants, actual argument lists, variable and designator references, structure constructors, and the top-level distinction between rvalues, function references, and assignable variables. In practice, this file sits on the front edge of the Fortran parser: it consumes tokens from the parser cursor, builds `gfc_expr` trees plus chained `gfc_ref` selectors, applies early semantic checks where the parser must disambiguate syntax, and leaves the remaining resolution work to later front-end passes.

## Important APIs And Data Structures

- `gfc_expr` is the central AST node built throughout the file. Helpers such as `gfc_get_constant_expr`, `gfc_get_character_expr`, `gfc_get_logical_expr`, `gfc_get_expr`, and `gfc_get_structure_constructor_expr` allocate expression nodes for literals, variables, function calls, substrings, complex constants, and structure constructors.
- `gfc_ref` represents trailing designators on a base expression. `gfc_match_varspec` extends a reference chain with `REF_ARRAY`, `REF_COMPONENT`, `REF_SUBSTRING`, and `REF_INQUIRY` nodes, while `extend_ref` manages chain growth.
- `gfc_symbol`, `gfc_symtree`, `gfc_component`, and `gfc_namespace` drive symbol lookup and semantic disambiguation. The file repeatedly queries or mutates symbol state through `gfc_find_symbol`, `gfc_find_sym_tree`, `gfc_get_sym_tree`, `gfc_get_ha_sym_tree`, `gfc_set_sym_referenced`, `gfc_add_flavor`, and `gfc_add_function`.
- Literal conversion helpers are split by type: `convert_integer`, `convert_unsigned`, `convert_real`, and `convert_complex`. They use GMP/MPFR/MPC-backed fields inside `gfc_expr` values and rely on `gfc_validate_kind`, `gfc_range_check`, and unsigned bit-width metadata such as `gfc_unsigned_kinds[k].bit_size`.
- Literal matchers form a layered API:
  - `match_kind_param`, `get_kind`, `gfc_check_digit`, and `match_digits` handle low-level lexical pieces.
  - `match_integer_constant`, `match_unsigned_constant`, `match_hollerith_constant`, `match_boz_constant`, `match_real_constant`, `match_string_constant`, `match_logical_constant`, and `match_complex_constant` each build one literal family.
  - `gfc_match_literal_constant` is the public dispatcher.
- Argument parsing is centered on `gfc_actual_arglist`, populated by `match_actual_arg`, `match_keyword_arg`, `match_arg_list_function`, and public entry `gfc_match_actual_arglist`. The file-level global `matching_actual_arglist` tracks nested parsing contexts and affects downstream diagnostics and interpretation.
- Structure-constructor support uses a temporary linked list `gfc_structure_ctor_component` to normalize parsed arguments before `build_actual_constructor` orders them into a `gfc_constructor_base`.
- Attribute queries are exposed through `gfc_variable_attr`, `gfc_expr_attr`, and `gfc_caf_attr`. These functions traverse reference chains to compute effective dimensionality, pointer/allocatable state, target status, coarray information, and inquiry-induced restrictions.
- Top-level parser entry points in this file are `gfc_match_literal_constant`, `gfc_match_actual_arglist`, `gfc_match_varspec`, `gfc_match_structure_constructor`, `gfc_match_rvalue`, `gfc_match_variable`, and `gfc_match_equiv_variable`.

## Control Flow

Literal parsing is organized as an ordered cascade. `gfc_match_literal_constant` tries complex constants first, then strings, BOZ literals, reals, Hollerith, unsigned literals when enabled, integers, and finally logical constants. That order matters because several syntactic forms overlap: for example, `match_string_constant` must reject postfixed BOZ syntax, and real parsing has logic to avoid consuming operator spellings such as `.eq.` while scanning decimal points and exponent markers. Each matcher performs token-level scanning with `gfc_next_ascii_char`, `gfc_next_char`, `gfc_peek_ascii_char`, and `gfc_gobble_whitespace`, then rewinds `gfc_current_locus` on `MATCH_NO` so later alternatives can run.

String and substring handling has its own two-phase scan. `match_string_constant` first determines character kind, including named kind parameters before a quote delimiter, then measures string length using `next_string_char`, allocates the target expression, and rereads the contents to populate the character buffer with escape and doubled-delimiter handling. It optionally attaches a substring reference through `match_substring` and, when substring bounds are constant, eagerly resolves and simplifies the substring so the result can participate in contexts like `DATA` statements.

Complex constants are parsed by recognizing `(real_part, imag_part)` using `match_complex_part`, which accepts parameter symbols, real literals, or integer literals. After both halves are parsed, `match_complex_constant` chooses a target real kind, inserts conversions as needed via `gfc_convert_type`, and then constructs a constant complex expression with `convert_complex`.

Argument-list parsing is a stateful loop. `gfc_match_actual_arglist` enters after an opening `(`, increments `matching_actual_arglist`, and then repeatedly fills `gfc_actual_arglist` nodes until `)`. Within each slot it handles alternate returns, PDT parameter specs, GNU argument-list functions like `%VAL`, keyword arguments, and ordinary expressions or procedure arguments. Once any keyword is seen, all subsequent arguments must be keyworded. It also rewrites PDT-kind component references to their initializer expressions for contexts that need initialization expressions immediately.

`gfc_match_varspec` is the core designator parser. Starting from a base variable expression, it incrementally matches array/coarray selectors, component references, intrinsic inquiry part refs (`%re`, `%im`, `%kind`, `%len`), procedure-pointer component calls, type-bound procedure calls, and trailing substrings. This function also performs substantial early semantic steering because Fortran syntax is ambiguous without type knowledge. It attempts to infer unknown types from associate targets, generic resolution opportunities, default typing, inquiry refs, PDT templates, and available derived-type components. The function both extends the `gfc_ref` chain and updates `primary->ts` as each suffix changes the effective expression type.

Rvalue parsing in `gfc_match_rvalue` is the top-level disambiguator for names. After symbol lookup and special handling for hidden procedure-pointer results or implied-do indices, the control flow branches on symbol flavor:
- variables and parameters become `EXPR_VARIABLE` or copied constants plus `gfc_match_varspec`;
- procedures and function-like unknowns attempt `gfc_match_actual_arglist` and become `EXPR_FUNCTION`;
- generic or derived-type symbols may be routed into structure-constructor handling;
- unknown names are classified heuristically as scalar variables, substring references, arrays/coarrays, or function references based on following syntax and typing.

Assignable-variable parsing in `match_variable` is a stricter sibling to rvalue parsing. It rejects non-lvalues, prevents invalid uses in interface/module/contains contexts by narrowing lookup behavior, applies flavor assignment only when syntactically justified, and finishes through `gfc_match_varspec`. This is the entry point used when the grammar requires a designator valid on the left-hand side or inside `EQUIVALENCE`.

Structure constructors are parsed as function-like argument lists first, then normalized later. `gfc_match_structure_constructor` builds an `EXPR_FUNCTION` shell, parses the actual argument list, and delegates to `gfc_convert_to_structure_constructor`. That conversion stage maps positional or named actuals onto components, handles parent-type constructor cases for extensions, injects default initializers or null expressions for omitted allocatable components, checks duplicates and invalid names, and emits the final ordered constructor chain as `EXPR_STRUCTURE`.

## Dependencies

- Parser/token machinery: `gfc_current_locus`, `gfc_gobble_whitespace`, `gfc_next_ascii_char`, `gfc_peek_ascii_char`, `gfc_next_char`, `gfc_next_char_literal`, `gfc_match_char`, `gfc_match`, `gfc_match_name`, `gfc_match_expr`, `gfc_match_init_expr`, `gfc_match_array_ref`, and `gfc_match_st_label` are core dependencies from the front-end parser/matcher layer.
- Symbol and namespace services: `gfc_find_symbol`, `gfc_find_sym_tree`, `gfc_get_sym_tree`, `gfc_get_ha_sym_tree`, `gfc_find_component`, `gfc_find_typebound_proc`, `gfc_find_derived_types`, `gfc_find_dt_in_generic`, `gfc_use_derived`, `gfc_get_default_type`, and `gfc_set_default_type` connect this parser code to name resolution and derived-type metadata.
- Semantic resolution helpers: `gfc_resolve_expr`, `gfc_resolve_substring`, `gfc_reduce_init_expr`, `gfc_simplify_expr`, `gfc_convert_type`, `gfc_complex2real`, `gfc_int2real`, `gfc_is_intrinsic`, `gfc_traverse_expr`, and `gfc_is_coindexed` are used for early disambiguation and constant folding.
- Diagnostics and standards gating: `gfc_error`, `gfc_error_now`, `gfc_warning`, `gfc_warning_now`, `gfc_notify_std`, `gfc_invalid_boz`, `gfc_push_error`, `gfc_pop_error`, and `gfc_clear_warning` are heavily interleaved with parsing so syntax choices can be accepted, rejected, or downgraded depending on language mode.
- Arithmetic libraries: integer, real, and complex constant construction depends on GMP/MPFR/MPC via `mpz_set_str`, `mpfr_set_str`, `mpfr_neg`, `mpfr_sub`, `mpfr_cmp_ui`, and `mpc_set_fr_fr`.
- Constructor helpers: `gfc_constructor_append_expr`, `gfc_constructor_free`, and `gfc_copy_array_spec` support structure-constructor and array metadata assembly.
- Global option state influences behavior throughout the file, including `pedantic`, `flag_integer4_kind`, `flag_real4_kind`, `flag_real8_kind`, `flag_dec`, `flag_unsigned`, `flag_backslash`, `flag_dollar_ok`, `warn_underflow`, `warn_conversion_extra`, `warn_ampersand`, `warn_line_truncation`, and `gfc_option.allow_std`.

## Integration Points

- The parser depends on `gfc_match_literal_constant` to recognize standalone literals during expression parsing, so changes here affect every grammar path that accepts constants.
- `gfc_match_actual_arglist` is reused both for ordinary procedure calls and for PDT type-parameter lists, which means its keyword-ordering and special-form behavior affects function invocation, derived-type instantiation, and structure constructors.
- `gfc_match_varspec` is the main bridge between syntactic parsing and semantic reference modeling. Downstream resolution, data-ref validation, coarray rules, and code generation all depend on the `gfc_ref` chains built here being structurally correct.
- `gfc_match_rvalue` and `gfc_match_variable` are front-door APIs used by larger expression and statement parsers. They establish whether a token sequence is a variable reference, function call, procedure designator, or constructor, and therefore influence later parse branches outside this file.
- `gfc_convert_to_structure_constructor` integrates tightly with derived-type metadata and constructor lowering. The structure expression it produces is later consumed by initialization, constant-folding, and semantic validation logic elsewhere in the Fortran front end.
- Attribute helpers (`gfc_expr_attr`, `gfc_variable_attr`, `gfc_caf_attr`) are utility entry points consumed outside this file to query effective expression properties after reference parsing. Coarray and polymorphism logic in later phases relies on these computations.

## Risks

- The file contains several syntax disambiguation heuristics tied to partial semantic knowledge, especially in `gfc_match_varspec` and `gfc_match_rvalue`. Small changes can shift whether ambiguous text is classified as a variable, function call, inquiry ref, PDT constructor, or derived-type component access.
- Parsing and diagnostics are tightly coupled. Many branches intentionally return `MATCH_NO` after rewinding the locus so another matcher can try, while others commit to `MATCH_ERROR` only after observing enough syntax. Incorrect error/rewind behavior would create either false syntax errors or silent misparses.
- Unknown-type inference for associate names, default typing, and derived-type lookup is fragile. The code explicitly mutates symbol types during parsing to keep nested references legal; that creates risk of premature or incorrect typing when resolving ambiguous constructs.
- Legacy and extension support broadens the state space: Hollerith constants, BOZ postfix syntax, `q` exponents, DEC defaults, `%LOC/%REF/%VAL`, backslash escapes, alternate returns, and unsigned literals all sit in this file and can interact with standard-mode diagnostics in non-obvious ways.
- Structure-constructor conversion is order-sensitive and must reconcile inheritance, default initialization, allocatable/null defaults, named vs positional arguments, and PDT instances. Failures here can produce malformed constructor trees even when the parse shape looks valid.
- Attribute computation is duplicated in related but not identical forms (`gfc_variable_attr` vs `caf_variable_attr`). Divergence between those interpretations can produce coarray-specific bugs that are hard to trace back to parsing.

## Test/Build Signals

- The file emits many targeted diagnostics that can serve as behavioral anchors for tests, including messages for missing kind parameters, invalid kinds, range overflow/underflow, BOZ syntax errors, unterminated strings, invalid substring syntax, duplicate keyword arguments, missing keywords after keyword arguments begin, unexpected member refs on non-derived types, invalid inquiry refs, and illegal structure-constructor component initialization.
- Standards conformance checks are explicit and testable through mode-dependent expectations: GNU-only argument list functions, F2003/F2008 inquiry refs and structure-constructor features, legacy Hollerith and `%LOC`, DEC exponent/default behavior, and nonstandard BOZ postfix or `X` hexadecimal syntax.
- `gfc_range_check`, unsigned conversion normalization, and trailing-digit warnings provide numeric literal regression points for integer overflow, real underflow/overflow, and excess-precision warnings.
- Because `primary.cc` is a parser front-end file with no standalone main or unit harness in this subset, the practical build signal is successful front-end compilation plus parser tests that exercise expression parsing paths. High-value regression coverage would focus on literals, ambiguous name/function cases, PDT constructor syntax, coarray/data-ref combinations, inquiry refs, and structure constructors with inheritance or omitted defaults.
