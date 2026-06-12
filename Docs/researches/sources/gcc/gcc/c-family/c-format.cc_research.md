# Research: sources/gcc/gcc/c-family/c-format.cc

## Purpose
`c-format.cc` implements GCC's `-Wformat` and format-attribute validation for C-family front ends. It validates `format` and `format_arg` attributes, parses format strings for standard and GCC-specific dialects, compares specifiers against actual argument types, emits rich diagnostics with substring highlighting and fix-it hints, and initializes dynamic type information for GCC-internal custom formats.

## Important APIs/data structures
- `function_format_info` stores the decoded attribute contract for a callee: format family, whether GCC diagnostic formatting is "raw", the format-string argument position, and the first variadic argument position.
- `format_check_results` accumulates per-call outcomes such as nonliteral leaves, extra args, empty strings, wide strings, and unterminated formats so the final warning policy can consider mixed cases.
- `format_check_context` packages the result accumulator, decoded format info, parameter list, argument locations, and a type-comparison callback for recursive checking.
- `decode_format_attr` decodes and validates the three arguments of a `format` attribute: format family, format argument number, and first formatted argument number.
- `handle_format_attribute` and `handle_format_arg_attribute` are the attribute handlers that front-end attribute processing calls.
- `check_function_format` is the main entry point used on calls to annotated or built-in format functions.
- `check_format_info`, `check_format_arg`, and `check_format_info_main` drive recursive analysis from the selected format argument down to literal leaves and individual conversion specifiers.
- The static tables `printf_length_specs`, `scanf_length_specs`, `*_flag_specs`, `*_flag_pairs`, `*_char_table`, and `format_types_orig` encode the accepted syntax and expected types for each format family.
- Dollar-operand support is tracked through global state (`dollar_arguments_used`, `dollar_arguments_pointer_p`, `dollar_max_arg_used`, etc.) managed by `init_dollar_format_checking`, `maybe_read_dollar_number`, `avoid_dollar_number`, and `finish_dollar_format_checking`.
- `format_type_warning`, `format_warning_at_char`, and `format_warning_substr` build location-aware diagnostics using `substring_loc`, range labels, and optional corrected substrings.
- Dynamic initialization helpers `init_dynamic_asm_fprintf_info`, `get_init_dynamic_hwi`, `init_dynamic_gfc_info`, and `init_dynamic_diag_info` patch format tables at runtime for internal GCC-only types such as `tree`, `gimple`, `locus`, `diagnostic_event_id_t`, and target-defined `HOST_WIDE_INT`.

## Control flow
- Attribute registration flows through `handle_format_attribute` or `handle_format_arg_attribute`.
- `decode_format_attr` canonicalizes the attribute name, validates numeric operands with `validate_constant`, rejects impossible layouts such as a format string after the formatted arguments, and records the format family.
- `handle_format_attribute` verifies the annotated parameter really is a string-like type via `check_format_string`, enforces `...` placement for argument-converting formats, rejects impossible `strftime`-style argument usage, and lazily installs dynamic or target-supplied format tables when required.
- During call checking, `check_function_format` scans the callee's attributes, skips redundant built-in/default formats when a more specific one is also present, and dispatches to `check_format_info`.
- `check_format_info` locates the format argument in the actual call, initializes `format_check_results`, and recursively visits possible constant leaves with `check_function_arguments_recurse`.
- `check_format_arg` normalizes the candidate format expression, extracts bytes and sizes from literals or null pointers, and forwards literal analysis to `check_format_info_main`.
- `check_format_info_main` parses the format string left to right: flags, width, precision, length modifier, conversion character, optional `$` numbering, and special behavior per `format_kind_info`.
- For each specifier, `check_format_types` and `format_type_warning` compare the expected GCC `tree` type against the actual argument type, accounting for pointer depth, typedef presentation, format dialect predicates, and fix-it generation.
- After parsing, result counters are summarized back in `check_format_info`, which decides whether to issue warnings for nonliteral formats, security-sensitive `printf(foo)` cases, extra args, `$` gaps, empty formats, wide strings, non-`char` arrays, or unterminated literals.

## Dependencies
- Core GCC front-end infrastructure: `tree`, attributes, builtins, `langhooks`, string pools, type nodes, and `check_function_arguments_recurse`.
- Diagnostic infrastructure: `diagnostic.h`, `substring-locations.h`, `c-family/c-type-mismatch.h`, and pretty-print markup support for colored ranges and expected/actual type labels.
- Objective-C and target hooks: `objc_string_ref_type_p`, `targetcm.string_object_ref_type_p`, `TARGET_FORMAT_TYPES`, `TARGET_OVERRIDES_FORMAT_ATTRIBUTES`, and optional `TARGET_OVERRIDES_FORMAT_INIT`.
- Runtime type discovery for GCC-internal formats depends on identifiers like `__gcc_host_wide_int__`, `tree`, `location_t`, `gimple`, `cgraph_node`, `string_slice`, `diagnostic_event_id_t`, `pp_element`, and `locus` being visible in the compilation context.

## Integration points
- Front-end attribute handling calls `handle_format_attribute` and `handle_format_arg_attribute` during declaration processing.
- Call checking integrates with semantic analysis via `check_function_format`, so any function declaration carrying `format` metadata participates in `-Wformat`.
- Built-in function declarations and target ports extend behavior by supplying extra format tables or override mappings.
- GCC's internal diagnostic formatting stack depends on the dynamic format families (`gcc_diag`, `gcc_tdiag`, `gcc_cdiag`, `gcc_cxxdiag`, `gcc_dump_printf`, `gcc_gfc`, `asm_fprintf`) to validate compiler-internal format strings.
- Warning options such as `-Wformat`, `-Wformat-security`, `-Wformat-nonliteral`, `-Wsuggest-attribute=format`, and pedantic mode directly steer branches in the checker.

## Risks
- The parser is table-driven but stateful; mistakes in static tables or in dollar-operand bookkeeping can misclassify arguments or duplicate/miss diagnostics.
- Many branches depend on subtle dialect state (`c_dialect_cxx`, `flag_isoc23`, `warn_long_long`, Objective-C mode, target overrides). Regressions can be mode-specific and hard to notice without matrix coverage.
- Dynamic initialization for internal formats assumes certain typedefs or tags exist and have exact shapes; a missing or malformed internal type produces user-visible errors or disables portions of checking.
- `TREE_VALUE` arguments are modified in place during validation, so callers must respect that side effect. That mutation contract is easy to break during refactors.
- The file blends user-facing standard formats and GCC-private formats. A change meant for one family can accidentally affect another if table predicates or shared helper behavior are wrong.

## Test/build signals
- The file includes `CHECKING_P` selftests in `namespace selftest`, with `c_format_cc_tests()` covering format-string synthesis (`test_get_format_for_type_printf`, `test_get_format_for_type_scanf`), modifier selection, and diagnostic range-label rendering.
- Rich diagnostics are exercised through selftest-only source snippets and reference printer output, which helps catch location/highlighting regressions in addition to semantic mismatches.
- Build-time signals include successful generation of `gt-c-family-c-format.h` references and compilation against target hooks and front-end type globals.
- Broader confidence comes from GCC testsuite cases for `-Wformat`, but within this file the strongest direct signal is the selftest block plus successful compiler builds across multiple targets and dialect modes.
