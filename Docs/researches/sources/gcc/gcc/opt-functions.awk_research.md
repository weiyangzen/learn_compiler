# Research: sources/gcc/gcc/opt-functions.awk

## Purpose
Supplies shared AWK helper functions for GCC's option-file generators, especially `opt[ch]-gen.awk`-style scripts that convert `.opt` metadata into C/C++ declarations and tables.

## Important APIs/data structures
- Flag parsing helpers: `flag_set_p`, `test_flag`, `flag_init`, `opt_args`, `opt_args_non_empty`.
- Argument/list helpers: `n_args`, `nth_arg`.
- Option-state helpers: `var_name`, `var_type`, `var_type_struct`, `var_set`, `var_ref`, `static_var`, `global_state_p`, `needs_state_p`.
- Naming helpers: `opt_sanitized_name`, `opt_enum`, `lang_sanitized_name`.
- Validation helpers: `integer_range_info`, `find_index`.
- Relies on shared AWK arrays such as `langs`, `macros`, `enum_type`, `enum_index`, and `host_wide_int`.

## Control flow
`BEGIN` initializes portable character classes. The rest of the file is purely functional: consuming scripts populate arrays like languages, enum metadata, and variable properties, then call these helpers while emitting generated option tables. Several helpers also emit `#error` lines directly when the option metadata is inconsistent, turning malformed `.opt` input into compile-time failures.

## Dependencies
- Consumed by other AWK generators, not standalone.
- Expects the caller to define option metadata arrays populated from `opt-read.awk`.
- Encodes assumptions from GCC option structures such as `struct cl_option` field order and `struct gcc_options` layout.

## Integration points
This is glue between declarative `.opt` records and generated `opts.*` artifacts. It centralizes policy for flags like `UInteger`, `Host_Wide_Int`, `Enum`, `Mask`, `InverseMask`, and target-state handling, so many generator scripts depend on its behavior staying stable.

## Risks
- AWK has no type checking; incorrect caller state silently produces bad generated code.
- Hardcoded knowledge of `cl_option` field order can desynchronize if GCC option structs change.
- Validation is uneven: some bad metadata becomes `#error`, while other mistakes may just emit wrong offsets or variable kinds.

## Test/build signals
The main signal is generator/build success. If a helper emits malformed C or a `#error`, the generated options build breaks. There are no embedded tests; reliability comes from GCC bootstrap and the option-generation pipeline.
