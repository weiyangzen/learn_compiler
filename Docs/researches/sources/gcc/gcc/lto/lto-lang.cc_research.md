# Research: sources/gcc/gcc/lto/lto-lang.cc

## Purpose
`lto-lang.cc` implements the synthetic “GNU GIMPLE” language frontend that lets GCC run LTO as if it were a frontend. It defines supported generic attributes, constructs builtin types/functions that the original language frontends would usually supply, maps command-line options into LTO-specific flags, and publishes the `lang_hooks` table that connects the generic compiler driver to LTO object parsing and output.

## Important APIs/data structures
- Attribute layer:
  - `lto_gnu_attributes`, `lto_format_attributes`, and `lto_attribute_table` define the generic attribute set accepted in streamed GIMPLE.
  - Handlers such as `handle_noreturn_attribute`, `handle_const_attribute`, `handle_nonnull_attribute`, `handle_returns_twice_attribute`, and `ignore_attribute` apply or ignore attribute semantics on streamed nodes.
- Builtin layer:
  - `enum built_in_attribute`, `built_in_attributes[]`
  - `enum lto_builtin_type`, `builtin_types[]`
  - `def_fn_type`, `builtin_type_for_size`, `def_builtin_1`, `lto_init_attributes`, and `lto_define_builtins`
- Option/init layer:
  - `lto_complain_wrong_lang_p`
  - `lto_init_options_struct`
  - `lto_handle_option`
  - `lto_post_options`
  - `lto_type_for_mode`
  - `lto_init`
- Symbol/name helpers:
  - `lto_set_decl_assembler_name` uniquifies non-public file-scope names so different TUs do not collide.
  - `lto_register_builtin_type` records extra builtin types for later mode lookup.
- Dump registration:
  - `lto_register_dumps` creates `.lto-link`, `.lto-decl-merge`, and `.lto-partition` dump streams.
- `struct lang_hooks lang_hooks = LANG_HOOKS_INITIALIZER;` is the central exported integration object.

## Control flow
The file does not have a single `main`; instead it participates through hooks. During compiler startup, generic frontend logic consults `lang_hooks`. `lto_init` runs as `LANG_HOOKS_INIT`: it marks the process as in-LTO mode, decides whether LTO output generation is required, builds common tree nodes, synthesizes missing frontend globals like `main_identifier_node`, constructs C-like type nodes, defines builtin types/functions, initializes target builtins, and attaches human-readable names to core builtin types for debug info.

Option parsing enters through `lto_handle_option`, which records resolution-file paths, `-fwpa`, and selected warnings. After parsing, `lto_post_options` reconciles mode flags such as `-fwpa`, `-fltrans`, and `-flinker-output=*`. This is where LTO decides whether it is doing incremental LTO linking, plain non-LTO relink output, PIE/DSO/executable codegen adjustments, default excess-precision policy, and forced `flag_merge_constants` for partition safety. It returns `false` so normal backend initialization continues.

When the compiler later needs a frontend parse step, `LANG_HOOKS_PARSE_FILE` points at `lto_main` from `lto-dump.cc` or the corresponding LTO frontend path, while section-emission hooks are redirected to `lto_obj_begin_section`, `lto_obj_append_data`, and `lto_obj_end_section`. Attribute handlers run as streamed declarations and types are reconstructed. Mode/type queries use `lto_type_for_mode`, which maps machine modes back to existing scalar, vector, complex, decimal-float, fixed-point, or registered builtin tree types. Name mangling for local file-scope declarations goes through `lto_set_decl_assembler_name` to ensure TU-local uniqueness after merge.

## Dependencies
- Core GCC frontend and tree infrastructure: `langhooks.h`, `langhooks-def.h`, `attribs.h`, `target.h`, `stor-layout.h`, `stringpool.h`, `tree.h`, `gimple.h`.
- LTO-specific integration headers: `lto.h`, `lto-tree.h`, `lto-common.h`.
- Builtin definition tables: `builtin-attrs.def`, `builtin-types.def`, and `builtins.def`.
- Object writer functions supplied by `lto-object.cc`.

## Integration points
- This file is the bridge between generic GCC frontend machinery and the LTO reader/writer world. Without its `lang_hooks` table, `lto1` and `lto-dump` could not be driven through the normal compilation framework.
- `LANG_HOOKS_PARSE_FILE` delegates actual file processing to `lto_main`, while `LANG_HOOKS_EH_PERSONALITY` points to `lto_eh_personality` from `lto-common.cc`.
- `LANG_HOOKS_BEGIN_SECTION` / `APPEND_DATA` / `END_SECTION` integrate directly with `lto-object.cc` for emitting LTO sections.
- Dump registration IDs created here are consumed later by symbol/declaration/partition merge code.

## Risks
- This file recreates enough frontend state to satisfy middle-end expectations, but it is intentionally not a real source-language frontend. Gaps between original frontend semantics and this synthetic environment can cause subtle LTO-only bugs.
- Attribute handlers often assert instead of recovering because they expect already-sanitized streamed IR. Corrupted or incompatible IR can therefore fail hard.
- `lto_post_options` rewrites global flags that have broad backend consequences. Misclassification of linker-output modes or partition state would affect code generation correctness.
- `lto_type_for_mode` contains a long, target-sensitive mapping ladder; missing cases can break builtins or streamed type recovery on less common targets and modes.

## Test/build signals
- `lto_register_dumps` creates explicit dump channels for LTO phases, giving visible hooks for debugging and regression tests.
- There are many `gcc_assert` / `gcc_unreachable` checks in attribute and mode/type mapping code, indicating the code expects strong invariants from streamed IR and target setup.
- Correct operation is indirectly visible when `lto1` accepts inherited frontend options quietly, recreates builtin types correctly in debug info, and can emit or inspect LTO sections through the registered hooks.
