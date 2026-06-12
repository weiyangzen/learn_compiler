# Research: sources/gcc/gcc/config/riscv/riscv-target-attr.cc

## Purpose
This file parses and applies RISC-V-specific `target(...)` and `target_version(...)` function attributes and pragma payloads. Its job is to validate attribute syntax, map textual settings onto RISC-V backend option structures, and preserve/restore surrounding `global_options` state so attribute validation does not corrupt the compiler's current target configuration.

It is therefore the glue between front-end attribute syntax and backend target-option materialization.

## Important APIs And Data Structures
- Anonymous-namespace class `riscv_target_attr_parser`
  - Tracks per-parse state:
    - duplicate-detection booleans for `arch`, `tune`, `cpu`, and `priority`
    - parsed `riscv_subset_list *m_subset_list`
    - diagnostic location `m_loc`
    - chosen `riscv_cpu_info`, `tune`, `priority`, and `max_vectorization` flag
  - Main handlers:
    - `handle_arch`
    - `handle_cpu`
    - `handle_tune`
    - `handle_priority`
    - `handle_max_vect`
    - `update_settings`
  - Internal helper `parse_arch` handles both full `rv32...`/`rv64...` strings and incremental `+ext,+ext` syntax.
- `struct riscv_attribute_info`
  - Declarative mapping from attribute name to parser member function and argument requirement.
- Attribute tables:
  - `riscv_target_attrs`: supports `arch`, `cpu`, `tune`, and flag-style `max-vectorization`.
  - `riscv_target_version_attrs`: supports `arch` plus integer `priority`.
- Public entry points:
  - `riscv_process_target_str`
  - `riscv_option_valid_attribute_p`
  - `riscv_process_target_attr_for_pragma`
  - `riscv_process_target_version_attr`
  - `riscv_process_target_version_str`
  - `riscv_option_valid_version_attribute_p`

## Control Flow
The core parse pipeline begins in `riscv_process_target_str`. It copies the incoming string slice, counts semicolons to detect malformed empty fields, tokenizes on `;`, and feeds each token to `riscv_process_one_target_attr`. That helper splits `name=value`, validates whether an argument is required or forbidden, looks up the attribute in the selected table, and dispatches to the corresponding `riscv_target_attr_parser` member.

`handle_arch` delegates to `parse_arch`, which has two distinct modes:
- Full architecture replacement when the string starts with `rv...`. This path enforces host XLEN compatibility (`rv64` on 64-bit targets, `rv32` on 32-bit targets), then parses the ISA string through `riscv_subset_list::parse`.
- Incremental extension editing when the string is a comma-separated `+ext` list. This path clones the current architecture, temporarily enables duplicate additions, parses each extension via `parse_single_ext`, then disables duplicates and calls `finalize`.

`handle_cpu` resolves a named CPU through `riscv_find_cpu`. If no architecture has been specified yet, it seeds `m_subset_list` from the CPU's default arch string. `handle_tune` resolves a tuning profile through `riscv_parse_tune`. `handle_priority` parses a decimal integer with `sscanf`. `handle_max_vect` is a simple boolean flip.

After all tokens are parsed, `update_settings` writes the collected state into a `gcc_options` object. It serializes the subset list back to an arch string, stores it with `ggc_strdup`, calls `riscv_set_arch_by_subset_list` to populate derived option bits, and fills CPU/tune/priority/vectorization fields.

The attribute-validation entry points wrap this parser with option-state management:
- `riscv_option_valid_attribute_p` saves current `global_options`, restores any existing function-specific target options for the declaration being processed, parses the new attribute payload, runs `riscv_override_options_internal`, builds a new target-option node, attaches it to the function, and finally restores the original global state.
- `riscv_option_valid_version_attribute_p` does the same for `target_version(...)`, except it starts from `target_option_current_node` when no function-specific state exists.
- `riscv_process_target_attr_for_pragma` reuses the same parser for `#pragma GCC target`.

## Dependencies
- GCC front-end and option infrastructure: `tree`, `TREE_LIST`, `STRING_CST`, `DECL_FUNCTION_SPECIFIC_TARGET`, `build_target_option_node`, `cl_target_option_save`, `cl_target_option_restore`, `global_options`, and `global_options_set`.
- Diagnostics: `location_t`, `error_at`, and explicit source-location plumbing.
- RISC-V backend option helpers and metadata:
  - `riscv-subset.h`
  - `riscv_find_cpu`
  - `riscv_parse_tune`
  - `riscv_set_arch_by_subset_list`
  - `riscv_override_options_internal`
- C-string tokenization/parsing helpers: `strtok_r`, `strcmp`, `strncmp`, `strchr`, `sscanf`.

## Integration Points
- Hooks into GCC target callbacks that validate and materialize function-specific attributes.
- Consumes and produces `cl_target_option` / `gcc_options` state, making it part of the compiler's per-function multiversioning and attribute pipeline.
- Depends directly on `riscv_subset_list` for all architecture-string semantics, so any change in subset parsing behavior propagates here.
- `target_version` support and the `priority` field feed function multiversion dispatch ordering.
- `max-vectorization` gives source-level control over a RISC-V backend vectorization option without requiring global command-line changes.

## Risks
- The file mutates `global_options` as part of validation, so save/restore correctness is essential. A missed restore would leak one function's target settings into unrelated compilation state.
- `parse_arch` supports both full replacement and incremental extension syntax. That is flexible, but it increases ambiguity and error-surface around duplicate extensions, malformed `+ext` lists, and XLEN mismatches.
- The code intentionally allows repeated parsing from multiple callers but tries to suppress repeated subset diagnostics elsewhere via `riscv_subset_list::parse_failed`; if that contract changes, user-visible error behavior can become noisy or inconsistent.
- `handle_priority` accepts any `sscanf`-parsed integer and does not add range validation in this file. If downstream code expects bounded priorities, this layer will not catch invalid-but-integer values.
- Attribute tables are manual. Adding a new supported attribute requires updating both the table and handler implementation, so omissions manifest as "unknown attribute" rather than graceful ignore.

## Test/Build Signals
- Error paths are explicit and user-facing: duplicate attributes, missing arguments, forbidden arguments, malformed semicolon-separated lists, non-string trees, unknown CPU/tune names, bad arch syntax, and bad priority syntax all produce diagnostics here.
- Successful build behavior depends on the save/restore cycle around `global_options`; these entry points are part of attribute validation during compilation, so regressions tend to appear during frontend/backend integration rather than isolated unit tests.
- The file contains separate code paths for normal `target`, pragma processing, and `target_version`, which are natural test axes.
- `target_version("default")` is a special accepted string and is an observable semantic case that should remain covered.
