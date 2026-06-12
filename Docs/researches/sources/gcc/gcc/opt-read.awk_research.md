# Research: sources/gcc/gcc/opt-read.awk

## Purpose
Parses the normalized option-record stream and populates AWK arrays that later generators use to emit GCC option tables, enums, extra includes, target-save fields, and variable metadata.

## Important APIs/data structures
- Global counters: `n_opts`, `n_langs`, `n_target_save`, `n_extra_vars`, `n_enums`, etc.
- Core arrays: `opts`, `flags`, `help`, `langs`, `lang_numbers`, `enum_names`, `enum_type`, `enum_data`, `target_save_decl`, `extra_vars`, `extra_masks`, `target_vars`, `other_masks`.
- Uses helper functions from `opt-functions.awk`, especially `opt_args_non_empty`, `host_wide_int_var_name`, `test_flag`, and `find_index`.

## Control flow
`BEGIN` initializes counters, separators, and default `header_name`. Each record is classified by its first field: `Language`, `TargetSave`, `Variable`, `TargetVariable`, `HeaderInclude`, `SourceInclude`, `Enum`, `EnumValue`, or a normal option/mask record. Normal options are appended to `opts[]`, while `Mask(...)`-style pseudo-options are routed into either per-target-variable mask tracking or `extra_masks`. The script is effectively a parser/state builder; later AWK files consume the resulting arrays.

## Dependencies
- Expects input from `opt-gather.awk` with `FS=SUBSEP`.
- Requires helper functions and shared arrays from `opt-functions.awk`.
- Encodes GCC option metadata conventions like `Enum(Name,Type,...)`, `Var(...)`, and `Mask(...)`.

## Integration points
This is the central reader for the option-generation pipeline. Most later scripts depend on its populated arrays rather than reparsing the raw records themselves.

## Risks
- Parsing is convention-heavy and not defensive; malformed records can poison global arrays.
- Side effects are distributed across many arrays, so downstream scripts rely on undocumented invariants such as parallel indexing.
- The file has little validation beyond selected helper-triggered errors.

## Test/build signals
Primary signals are successful generation/compilation of option tables and stable bootstrap output. No standalone tests are present; regressions typically surface as generated-code diffs or compile failures in `opts` consumers.
