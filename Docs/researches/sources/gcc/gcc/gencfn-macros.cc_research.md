# Research: sources/gcc/gcc/gencfn-macros.cc

## Purpose
`gencfn-macros.cc` is a small host generator that derives grouped `combined_fn` helpers from GCC's builtin and internal-function definition tables. It emits either `CASE_CFN_*` switch macros (`-c`) or `define_operator_list` blocks (`-o`) for math and integer builtin families that exist in multiple width-specific variants.

## Important APIs/Data Structures
- `string_set`: `hash_set<nofree_string_hash>` used to hold builtin and internal-function names.
- `builtin_names[]`: populated from `builtins.def` via `DEF_BUILTIN`.
- `internal_fn_flt_names[]`, `internal_fn_int_names[]`: populated from `internal-fn.def`.
- `add_to_set`: bulk-loads null-terminated name arrays into a hash set.
- `is_group`: checks whether `BUILT_IN_<name><suffix>` exists for every suffix in a family.
- `print_case_cfn`: emits a `#define CASE_CFN_<name>` macro with `case CFN_*` arms.
- `print_define_operator_list`: emits a `(define_operator_list ...)` block for `match.pd`.
- Suffix families: `flt_suffixes`, `fltfn_suffixes`, `fltall_suffixes`, `int_suffixes`.

## Control Flow
`main` validates a single `-c` or `-o` mode argument, initializes builtin/internal name sets, and verifies that every internal floating or integer function has a complete builtin family. It then walks `builtin_names` in declaration order, filters names beginning with `BUILT_IN_`, and for each root checks whether it forms a complete float or integer suffix group. When a group exists, it emits either switch-case macros or operator lists, and for normal floating families it also checks for `_Float<N>` and `_Float<N>X` variants and emits `_FN` and `_ALL` forms. The program finishes by flushing stdout and failing if `have_error` was set by earlier validation.

## Dependencies
- Core generator/runtime headers: `bconfig.h`, `system.h`, `coretypes.h`, `errors.h`.
- GCC hash containers: `hash-table.h`, `hash-set.h`.
- Definition sources: `builtins.def`, `internal-fn.def`.
- Utility macros/functions used from shared headers: `ACONCAT`, `startswith`, `fatal`, `error`, `FATAL_EXIT_CODE`, `SUCCESS_EXIT_CODE`, `have_error`.

## Integration Points
- Produces case macros consumed by generated or handwritten switch logic over `combined_fn`.
- Produces `define_operator_list` forms specifically intended for `match.pd`.
- Encodes consistency expectations between `builtins.def` and `internal-fn.def`; generator failures expose mismatches in those definition files.

## Risks
- Group detection is convention-based: names must exactly match `BUILT_IN_<root><suffix>`, so naming drift in definition files silently changes grouping.
- Only the hardcoded suffix families are recognized; new width families require source edits here.
- `_Float<N>` support is only emitted for roots that also have the traditional float family because the code enters that branch only from `flt_suffixes`.
- Output order follows declaration order in `builtins.def`, so upstream reordering changes generated files even if semantic coverage is unchanged.

## Test/Build Signals
- The program is intended for the GCC build's generator phase and writes to stdout for redirection into generated files.
- Validation signals are strong: malformed CLI usage calls `fatal`, missing builtin companions call `error`, and any accumulated error or stdout flush failure returns `FATAL_EXIT_CODE`.
- There are no in-file unit tests; practical verification is successful generator execution and stable diffs in generated macro/operator-list outputs.
