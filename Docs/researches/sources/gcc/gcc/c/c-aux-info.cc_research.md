# Research: sources/gcc/gcc/c/c-aux-info.cc

## Purpose
This file implements GCC’s `-aux-info` emission for the C front end. It traverses GCC tree declarations and types, reconstructs C-like declarator syntax as strings, and writes one record per function declaration/definition to the auxiliary `.X` output file.

## Important APIs/Data Structures
- `enum formals_style { ansi, k_and_r_names, k_and_r_decls }`
- Global state:
  - `static const char *data_type`
  - `extern FILE *aux_info_file`
- String/declarator builders:
  - `affix_data_type`
  - `gen_formal_list_for_type`
  - `gen_formal_list_for_func_def`
  - `gen_type`
  - `gen_decl`
- Output entry point:
  - `gen_aux_info_record`

## Control Flow
- The file builds declarations inside-out to match C declarator syntax:
  - `gen_type` recursively wraps a seed string through pointer, array, and function layers
  - `data_type` is tracked separately and affixed late to preserve human-expected qualifier placement
- `gen_formal_list_for_type` emits prototype parameter text from `TYPE_ARG_TYPES`, with special handling for empty K&R-style lists, `void`, and variadics.
- `gen_formal_list_for_func_def` uses `DECL_ARGUMENTS` so definitions can include parameter names, not just types.
- `gen_aux_info_record` writes a file header on first use, emits encoded source-location metadata, prints the ANSI declaration, and for definitions also appends K&R-style parameter info for `unprotoize`-style workflows.

## Dependencies
- `c-tree.h` and GCC tree APIs
- String helpers such as `concat`, `reconcat`, `ASTRDUP`
- File I/O through `FILE *aux_info_file`

## Integration Points
- Called from C front-end declaration/definition processing when `flag_gen_aux_info` is enabled.
- Consumes both type-only information and function-definition parameter lists from GCC trees.
- The emitted format is designed for external tooling and legacy prototype-conversion workflows.

## Risks
- The reconstruction logic is string-heavy and closely tied to C declarator quirks, making it fragile for new type forms.
- It relies on a mutable global `data_type`, so reentrancy is not a design goal.
- Anonymous struct/union/enum handling is intentionally verbose and may be hard to keep aligned with newer language extensions.

## Test/Build Signals
- Build signal is successful compilation with C front-end tree APIs and aux-info globals.
- Functional signal is correct `.X` output under `-aux-info`, especially for pointers, arrays, variadics, typedefs, anonymous aggregates, `_BitInt`, and function definitions versus declarations.
