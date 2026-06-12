# Research: sources/gcc/gcc/fortran/intrinsic.cc

## Purpose
`intrinsic.cc` is the gfortran front end's registry and dispatch layer for intrinsic procedures during name resolution. It builds the tables that describe intrinsic functions, intrinsic subroutines, and implicit conversion helpers; matches user calls against those tables; validates actual arguments; performs compile-time simplification when possible; and synthesizes resolved symbols or conversion calls that later phases can lower into runtime entry points such as `_gfortran_*`.

## Important APIs/data structures
- Global registry state:
  - `gfc_intrinsic_namespace` stores the namespace that owns resolved intrinsic symbols.
  - `functions`, `subroutines`, `conversion`, and `char_conversions` hold `gfc_intrinsic_sym` tables for normal intrinsics and conversion intrinsics.
  - `next_sym`, `next_arg`, and counters `nfunc`, `nsub`, `nargs`, `nconv`, `ncharconv` support the two-pass table construction process.
- Context globals:
  - `gfc_current_intrinsic`, `gfc_current_intrinsic_arg[]`, and `gfc_current_intrinsic_where` track the intrinsic currently being validated so diagnostics can name the procedure and argument positions.
  - `gfc_init_expr_flag` tightens the accepted intrinsic set for initialization-expression checking.
- Registry helpers:
  - `gfc_type_letter` and `gfc_type_abi_kind` normalize type/kind pairs into ABI-facing conversion names.
  - `gfc_get_intrinsic_sub_symbol`, `gfc_get_intrinsic_function_symbol`, and `gfc_find_intrinsic_symbol` materialize or query resolved symbols inside `gfc_intrinsic_namespace`.
  - `find_conv` and `find_char_conv` map source/target `gfc_typespec` pairs to synthetic conversion intrinsics.
- Table-building helpers:
  - `add_sym` is the core varargs constructor for `gfc_intrinsic_sym` plus linked `gfc_intrinsic_arg` formals.
  - `add_sym_0` through `add_sym_5`, `add_sym_1m`, `add_sym_1p`, and the `...s`/`..._intent` variants adapt concrete check/simplify/resolve signatures into the union-valued callback fields stored in each entry.
  - `make_generic`, `make_alias`, `make_noreturn`, `make_from_module`, `make_vararg`, and `set_attr_value` annotate the most recently added intrinsic entry.
- Lookup and policy APIs:
  - `gfc_find_function`, `gfc_find_subroutine`, `gfc_generic_intrinsic`, `gfc_specific_intrinsic`, `gfc_intrinsic_actual_ok`, and `gfc_is_intrinsic` expose the registry to the rest of semantic analysis.
  - `gfc_isym_id_by_intmod`, `gfc_isym_id_by_intmod_sym`, `gfc_intrinsic_function_by_id`, and `gfc_intrinsic_subroutine_by_id` bridge module-defined intrinsic IDs back to table entries.
- Interface resolution and conversion APIs:
  - `gfc_intrinsic_func_interface` and `gfc_intrinsic_sub_interface` are the main function-call and `CALL`-statement matching entry points.
  - `gfc_convert_type`, `gfc_convert_type_warn`, and `gfc_convert_chartype` insert pre-resolved intrinsic conversion calls.
  - `gfc_warn_intrinsic_shadow` implements the name-shadowing warning policy.

## Control flow
Initialization is explicit. `gfc_intrinsic_init_1` first runs `add_functions`, `add_subroutines`, and `add_conversions` in counting modes (`SZ_FUNCS`, `SZ_SUBS`, `SZ_CONVS`) to determine storage size, allocates one packed block for function/subroutine entries plus their formal arguments, allocates a separate conversion table, then reruns the same builders in `SZ_NOTHING` mode to fill the tables. Character conversions are built separately by `add_char_conversions`. `gfc_intrinsic_done_1` frees those allocations and the intrinsic namespace.

Function and subroutine registration is declarative but centralized. `add_functions` and `add_subroutines` enumerate every intrinsic, attach check/simplify/resolve callbacks, stamp standard-version metadata, and then group overload sets with `make_generic`. Normal lookup later relies on pointer-equal names interned through `gfc_get_string`, so `find_sym` canonicalizes incoming strings before scanning a table.

During call resolution, `gfc_intrinsic_func_interface` or `gfc_intrinsic_sub_interface` finds a candidate entry either by intrinsic-module ID or by name. The call arguments are normalized with helper routines such as `init_arglist`, `sort_actual`, `remove_nullargs`, and `check_arglist`. `do_ts29113_check` applies special rules for `NO_ARG_CHECK`, assumed-type, and assumed-rank arguments before the normal signature check runs. For callback-based validation, `do_check` explodes the linked actual-argument list into fixed arity and dispatches through the appropriate `gfc_check_f` union arm.

Generic functions are matched by trying each specific alternative in order, usually checking the generic's specific-head chain before falling back to the generic-name entry itself. After a successful match, the selected `gfc_intrinsic_sym` is stored on the expression, `do_simplify` attempts constant folding through the entry's simplify callback, and the symbol is marked intrinsic/procedural if it was still unresolved. Elemental intrinsics get a second `gfc_simplify_expr` pass so array-valued actuals can still fold.

Type conversion follows a parallel path. `gfc_convert_type_warn` and `gfc_convert_chartype` locate a synthetic conversion intrinsic via `find_conv` or `find_char_conv`, emit extension or value-change warnings based on flags like `warn_std`, `warn_conversion`, `flag_range_check`, and `flag_dec_char_conversions`, then replace the original expression with a pre-resolved conversion call produced by `gfc_build_conversion`. If the operand is constant, the conversion is simplified immediately through the same intrinsic simplification path.

## Dependencies
- GCC/gfortran front-end infrastructure from the included headers:
  - `config.h`, `system.h`, `coretypes.h`, `options.h`
  - `gfortran.h` for core AST/symbol/typespec definitions and helper services
  - `intrinsic.h` for the check/simplify/resolve prototypes
  - `diagnostic.h` for diagnostic state such as `errorcount`
- Heavily used external services, visible through calls in this file:
  - string interning and allocation: `gfc_get_string`, `XCNEWVAR`, `XCNEWVEC`
  - symbol and namespace management: `gfc_get_namespace`, `gfc_get_symbol`, `gfc_find_symbol`, `gfc_commit_symbol`, `gfc_free_namespace`, `gfc_intrinsic_symbol`
  - diagnostics and standard gating: `gfc_error`, `gfc_warning`, `gfc_warning_now`, `gfc_notify_std`, `gfc_check_intrinsic_standard`
  - expression utilities: `gfc_get_expr`, `gfc_build_conversion`, `gfc_simplify_expr`, `gfc_is_constant_expr`, `gfc_copy_shape`, `gfc_compare_types`

## Integration points
- This file is the bridge between parser/semantic-call nodes (`gfc_expr`, `gfc_code`, `gfc_actual_arglist`) and the large body of per-intrinsic logic declared in `intrinsic.h` and implemented elsewhere.
- Resolved symbols generated here target libgfortran-style runtime names through `lib_name`, typically prefixed with `_gfortran_`.
- Intrinsics imported from `ISO_C_BINDING` and `ISO_FORTRAN_ENV` integrate through `gfc_isym_id_by_intmod`, which maps module symbol IDs back into this registry.
- Conversion intrinsics created here are reused by general type-conversion code, not only direct user calls, so the registry feeds both semantic checking and expression rewriting.
- Warning paths such as `gfc_warn_intrinsic_shadow` integrate with broader symbol-declaration handling to catch user procedures that collide with standard intrinsic names.

## Risks
- The registration data is large and manually maintained. A wrong `add_sym_*` variant, mismatched formal metadata, or missing `make_generic` call can silently misroute overload resolution.
- `do_check` hard-codes support for up to six fixed arguments and aborts with `gfc_internal_error` beyond that, so arity growth relies on parallel maintenance of helper shapes and `MAX_INTRINSIC_ARGS`.
- Lookup depends on interned-string pointer equality after `gfc_get_string`; misuse of non-interned names elsewhere would break matching subtly.
- Standard-conformance behavior is spread across per-entry metadata and dynamic flags such as `gfc_init_expr_flag`, `warn_std`, `flag_dec_char_conversions`, and `gfc_option.allow_std`, which makes regressions easy when adding new intrinsics or standards.
- Conversion rewriting mutates expressions in place and preserves rank/shape manually; mistakes there can create type-correct but structurally inconsistent ASTs.

## Test/build signals
- The file is central semantic infrastructure: it includes GCC front-end headers, allocates compiler-owned tables, and emits diagnostics directly, so build failures here would likely be compile-time type/signature issues rather than link-only problems.
- The two-pass sizing/fill scheme in `gfc_intrinsic_init_1` is a clear maintenance hotspot; changes to registration helpers should be validated by compiler bootstrap or at least by rebuilding the gfortran front end.
- No standalone tests live in this file. The most relevant signals are semantic tests for intrinsic resolution, standards gating, conversion warnings, initialization-expression legality, and intrinsic-module overloads.
- I did not run builds or tests in this task, so there is no runtime verification signal beyond static inspection of the source.
