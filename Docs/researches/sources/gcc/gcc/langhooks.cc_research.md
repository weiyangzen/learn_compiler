# Research: sources/gcc/gcc/langhooks.cc

## Purpose
`langhooks.cc` supplies the default implementations behind GCC's language hook system. It provides no-op hooks, generic diagnostics behavior, builtin declaration helpers, default type and decl utilities, OpenMP fallbacks, LTO section handling, and language-family detection helpers.

## Important APIs/Data Structures
- Generic default helpers:
  - `lhd_do_nothing`, `lhd_do_nothing_t`, `lhd_do_nothing_f`
  - `lhd_pass_through_t`
  - `lhd_return_null_tree`, `lhd_return_null_const_tree`
  - `lhd_do_nothing_iii_return_null_tree`
- Option/diagnostic hooks:
  - `lhd_post_options`
  - `lhd_initialize_diagnostics`
  - `lhd_init_options`
  - `lhd_complain_wrong_lang_p`
  - `lhd_handle_option`
  - `lhd_print_error_function`
- Decl/type helpers:
  - `lhd_warn_unused_global_decl`
  - `lhd_set_decl_assembler_name`
  - `lhd_overwrite_decl_assembler_name`
  - `lhd_type_for_size`
  - `lhd_get_alias_set`
  - `lhd_decl_printable_name`
  - `lhd_dwarf_name`
  - `lhd_types_compatible_p`
  - `lhd_make_node`
  - `lhd_simulate_enum_decl`
  - `lhd_simulate_record_decl`
  - `lhd_enum_underlying_base_type`
- OpenMP defaults:
  - `lhd_omp_predetermined_sharing`
  - `lhd_omp_predetermined_mapping`
  - `lhd_omp_assignment`
  - `lhd_omp_finish_clause`
  - `lhd_omp_array_size`
  - `lhd_omp_deep_mapping_p`
  - `lhd_omp_deep_mapping_cnt`
  - `lhd_omp_deep_mapping`
  - `lhd_omp_mapper_lookup`
  - `lhd_omp_extract_mapper_directive`
  - `lhd_omp_map_array_section`
  - `lhd_omp_scalar_p`
  - `lhd_omp_get_decl_init`
  - `lhd_omp_finish_decl_inits`
  - `lhd_omp_firstprivatize_type_sizes`
- Builtin and LTO helpers:
  - `add_builtin_function`
  - `add_builtin_function_ext_scope`
  - `simulate_builtin_function_decl`
  - `add_builtin_type`
  - `lhd_begin_section`
  - `lhd_append_data`
  - `lhd_end_section`
- Misc helpers:
  - `global_decl_processing`
  - `lhd_finalize_early_debug`
  - `lang_GNU_C`, `lang_GNU_CXX`, `lang_GNU_Fortran`, `lang_GNU_OBJC`

## Control Flow
- Most defaults are intentionally trivial, but a few carry meaningful control flow:
  - `global_decl_processing` pauses parsing time accounting, reverses the current decl chain into a vector, wraps up global declarations, then resumes parsing accounting.
  - `lhd_print_error_function` prints contextual diagnostics only when the current function changed, handling top-level, member-function, and inlined-origin cases.
  - `lhd_set_decl_assembler_name` derives assembler names differently for public/file-scope declarations versus local statics, delegating mangling to the target hook when appropriate.
  - `build_builtin_function` centralizes builtin declaration construction, and the exported builtin helpers then route that declaration through the appropriate front-end hook.
  - LTO section hooks save the current output section, switch to a named debug/excluded section, emit data, and restore the previous section on completion.

## Dependencies
- Depends on a wide swath of language-independent GCC infrastructure: diagnostics, trees, attributes, gimplification, output sections, cgraph, debug hooks, string pools, and timevars.
- Uses the global `lang_hooks` table as both a dependency and an extension point, especially in functions that round-trip through front-end callbacks.
- Depends on target hooks through `targetm.mangle_decl_assembler_name`.

## Integration Points
- This file is the runtime counterpart to `langhooks-def.h`: the macro defaults there point at these `lhd_*` symbols.
- Front ends inherit these behaviors unless they override individual hooks in their own `lang_hooks` instance.
- Middle-end and diagnostic code call through `lang_hooks`, but many default implementations here are also directly reusable helpers for front ends.
- Builtin construction functions are central integration points between target-provided builtins, front-end scope handling, and declaration attributes.

## Risks
- Some defaults are placeholders that deliberately `gcc_unreachable()` or return null/error markers; front ends that rely on them in unsupported scenarios will fail hard.
- The file mixes true defaults, generic helpers, and policy decisions; front ends must know which hooks are safe to inherit and which must be replaced.
- Diagnostic formatting and assembler-name generation are user-visible behaviors, so subtle changes here can affect many languages at once.
- LTO section handling relies on a single `saved_section` static, so correct begin/end pairing is important.

## Test/Build Signals
- No local selftest block is visible, but this file sits on shared front-end infrastructure paths, so misbehavior tends to show up quickly across many language testsuites.
- Successful builds require strict agreement between these implementations, the signatures in `langhooks.h`, and the macro defaults in `langhooks-def.h`.
