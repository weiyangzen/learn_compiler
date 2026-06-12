# Research: sources/gcc/gcc/c-family/c-format.h

## Purpose
`c-format.h` is the schema header for GCC's C-family format checking machinery. It does not perform checking itself; instead it defines the enums, descriptor structs, and type-construction macros that let `c-format.cc` describe `printf`, `scanf`, `strftime`, GCC-internal diagnostic formats, and target-specific extensions in table form.

## Important APIs/data structures
- `enum format_lengths` enumerates all meaningful length modifiers GCC distinguishes during checking, including standard modifiers (`h`, `l`, `ll`, `L`, `z`, `t`, `j`) and GCC/C23-specific width families (`w8`, `wf16`, etc.).
- `enum format_std_version` records the language standard level where a feature became valid. `STD_C9L` is a compatibility split used for C99 `long long` handling under `-Wno-long-long`.
- Format-kind flags such as `FMT_FLAG_ARG_CONVERT`, `FMT_FLAG_USE_DOLLAR`, and `FMT_FLAG_PARSE_ARG_CONVERT_EXTERNAL` define high-level parsing and semantic behavior for a whole format family.
- `format_length_info` describes a supported length modifier, optional doubled spelling, associated `format_lengths` indices, and whether matching is width-based rather than strict type identity.
- `format_type_detail` binds one conversion+length combination to a GCC `tree` type and optional user-facing type name.
- `format_char_info` is the core conversion table row: conversion characters, pointer indirection depth, per-length accepted types, allowed flags, auxiliary semantic flags, and optional chained argument descriptors for multi-argument specifiers.
- `format_flag_spec` and `format_flag_pair` model legal flags and illegal/ignored flag combinations.
- `format_kind_info` describes a whole format dialect: conversion tables, flag tables, pseudo-flag characters for width/precision/length/suppression, and expected types for `*` width/precision operands.
- `target_ovr_attr` defines target override mappings from generic attribute names like `printf` to system-default spellings like `gnu_printf` or a target-specific variant.
- The `T89_*`, `T99_*`, `T23_*`, `BADLEN`, `NOARGUMENTS`, and `NOLENGTHS` macros are table-construction helpers used heavily in `c-format.cc` to keep large static descriptor tables readable.

## Control flow
This header has no executable control flow. Its effective "flow" is declarative:
- Front-end format handlers consume `format_kind_info` tables built from these types.
- Checker code indexes `format_char_info.types[FMT_LEN_*]` after parsing length and conversion characters.
- Pedantic/version diagnostics compare feature metadata against `format_std_version`.
- Target code can extend or override base behavior by supplying extra `format_kind_info` arrays and `target_ovr_attr` mappings.

## Dependencies
- Relies on GCC's `tree` type system and global type nodes such as `integer_type_node`, `size_type_node`, `dfloat32_type_node`, `wchar_type_node`, and related signed/unsigned variants.
- Assumes consumers understand GCC front-end concepts like attribute names, type variants, and target hooks.
- The macros referencing `local_*` nodes (`local_tree_type_node`, `local_gimple_ptr_node`, etc.) depend on runtime initialization performed in `c-format.cc`.

## Integration points
- `c-format.cc` is the primary consumer and populates static `format_kind_info` tables with these definitions.
- Target ports can provide `TARGET_FORMAT_TYPES` and `TARGET_OVERRIDES_FORMAT_ATTRIBUTES` that are structurally compatible with `format_kind_info` and `target_ovr_attr`.
- GCC internal diagnostic formats depend on these structures to express nonstandard specifiers that accept `tree`, `gimple`, `cgraph_node`, `pp_element*`, and similar compiler-internal types.

## Risks
- The header encodes a dense contract between parser tables and checker logic; mismatched indices, wrong `pointer_count`, or incorrect `format_std_version` metadata can silently produce wrong warnings.
- Macro-heavy table construction improves compactness but makes review harder; errors in macros like `NOLENGTHS` or the `T23_*` families propagate broadly.
- Runtime-initialized local type placeholders are represented here as ordinary `tree *` slots, so consumers must ensure initialization occurs before using format kinds that depend on them.
- New standards features require synchronized updates across enums, macros, static tables, and checker logic; partial updates can leave specifiers parsed but typed incorrectly.

## Test/build signals
- This header has no direct tests or build steps of its own.
- Validation is indirect through `c-format.cc` selftests, front-end attribute parsing, and compiler builds that instantiate the descriptor tables.
- Because the file is purely declarative, regressions tend to surface as changed `-Wformat` diagnostics, failed selftests in the checker implementation, or target-specific attribute mismatches at compile time.
