# Research: sources/gcc/gcc/d/d-attribs.cc

## Purpose
`d/d-attribs.cc` is the D front end's bridge between D user-defined attributes and GCC's internal attribute system. It defines the attribute tables visible to D code, recognizes `gcc.attribute` UDAs, and implements machine-independent and D-specific handlers that validate and apply attribute semantics to GCC trees.

## Important APIs/data structures
- Attribute specification tables:
  - `d_langhook_common_attributes` for internal built-in function marking
  - `d_langhook_gnu_attributes` for user-facing `gcc.attribute` UDAs
  - exported `d_langhook_common_attribute_table` and `d_langhook_gnu_attribute_table`
- Exclusion tables enforcing mutually exclusive attributes, e.g. `attr_noreturn_exclusions`, `attr_inline_exclusions`, `attr_target_clones_exclusions`, `attr_alloc_exclusions`.
- UDA plumbing:
  - `uda_attribute_p` checks whether a name is recognized by common, D, target, or target-specific attribute tables.
  - `build_attributes` scans `Expressions *eattrs`, filters for `gcc.attribute.Attribute`, folds CTFE calls, validates names, converts arguments to GCC `tree` nodes, and builds the chained attribute list.
  - `apply_user_attributes` retrieves UDAs from a `Dsymbol` and applies them via `decl_attributes`.
- Handler families:
  - built-in/common handlers like `handle_noreturn_attribute`, `handle_const_attribute`, `handle_nonnull_attribute`, `handle_fnspec_attribute`, `handle_omp_declare_simd_attribute`
  - D-specific wrappers/validators such as `d_handle_target_attribute`, `d_handle_optimize_attribute`, `d_handle_section_attribute`, `d_handle_alloc_size_attribute`, `d_handle_visibility_attribute`, `d_handle_no_sanitize_attribute`, `d_handle_simd_attribute`, `d_handle_used_attribute`
- Heavily used GCC tree helpers and flags:
  - `DECL_ATTRIBUTES`, `TREE_TYPE`, `TREE_PUBLIC`, `TREE_USED`, `DECL_PRESERVE_P`, `build_tree_list`, `tree_cons`, `lookup_attribute`, `positional_argument`, `set_user_assembler_name`

## Control flow
- Attribute application starts in `apply_user_attributes`:
  - extract UDAs from the D symbol;
  - set `input_location` to the symbol location for diagnostics;
  - convert qualifying UDAs with `build_attributes`;
  - pass the resulting tree list to `decl_attributes`.
- `build_attributes` is the key translation routine:
  - expands tuple UDAs;
  - filters for symbols coming from module `gcc.attribute`;
  - CTFE-interprets call expressions so attribute objects become struct literals;
  - validates the first field as a non-empty string attribute name;
  - checks recognition with `uda_attribute_p`;
  - converts remaining fields into chained GCC tree arguments.
- Each handler validates context and either mutates the declaration/type or suppresses installation through `*no_add_attrs = true`.
  - Examples:
    - `handle_noreturn_attribute` and `handle_const_attribute` mutate function or function-pointer type flags.
    - `d_handle_alloc_size_attribute` rewrites D-style positional arguments into the form GCC expects and truncates extra D-specific arguments.
    - `d_handle_no_sanitize_attribute` parses string arguments into a bitmask and merges with any existing `no_sanitize` state.
    - `d_handle_register_attribute` validates a string register name and marks the variable as a hard register.
    - `d_handle_simd_attribute` translates D's `simd` shorthand into an `omp declare simd` attribute node.

## Dependencies
- D front-end AST and semantic headers from `dmd/*`.
- GCC tree/attribute infrastructure: `tree.h`, `attribs.h`, `stringpool.h`, `fold-const.h`, `opts.h`, `cgraph.h`, `varasm.h`.
- Target hooks and target-specific attribute tables via `target.h` and `common/common-target.h`.
- Local D-to-tree conversion helpers from `d-tree.h`.

## Integration points
- This file is part of the D front end's language hooks and cooperates directly with GCC's generic attribute application engine.
- It bridges compile-time D constructs (`UserAttributeDeclaration`, `Expression`, CTFE results) to middle-end-visible `tree` attributes.
- It also respects target-specific attribute availability by consulting `targetm.attribute_table`.

## Risks
- The UDA translation path depends on specific compile-time shapes, especially `gcc.attribute.Attribute` lowering to a struct literal; changes in the D front end or library contract can silently break attribute recognition.
- Many handlers mutate tree flags directly, so mismatches with GCC's generic attribute semantics could create front-end-specific divergence.
- Validation coverage is uneven: some attributes only warn on misuse, others hard-error, and some silently set `no_add_attrs`; diagnostics consistency is a maintenance risk.
- `d_handle_alloc_size_attribute` and `d_handle_no_sanitize_attribute` rewrite argument trees in place, which is subtle and easy to regress.

## Test/build signals
- The file emits warnings/errors through normal attribute diagnostics, which are the main runtime validation signal.
- Successful compilation and linking depend on the attribute tables matching `attribute_spec` expectations and handler signatures.
- Functional confidence comes from D front-end tests covering `gcc.attribute` UDAs, target attributes, and error/warning behavior rather than from isolated unit tests in this file.
