# Research: sources/gcc/gcc/attr-fnspec.h

## Purpose

`attr-fnspec.h` defines `attr_fnspec`, GCC's parser/view object for the internal `"fn spec"` attribute string. The class turns a compact side-effect encoding into query methods that alias analysis, escape analysis, call optimization, and builtin modeling can use without repeatedly reparsing the raw string.

## Important APIs and data structures

- Core representation:
  - `const char *str`, `unsigned len`: raw spec string and length.
  - `return_desc_size = 2`, `arg_desc_size = 2`: fixed field widths for return and per-argument descriptors.
  - `arg_idx(i)`: computes the starting offset of argument `i`'s descriptor.
- Constructors:
  - from `const char*` with or without explicit length;
  - from a `const_tree` string identifier;
  - default empty constructor for unknown specs.
- Query APIs:
  - high-level presence: `known_p`, `arg_specified_p`.
  - per-argument access properties: `arg_direct_p`, `arg_used_p`, `arg_readonly_p`, `arg_maybe_read_p`, `arg_maybe_written_p`, `arg_noescape_p`.
  - size/copy relationships: `arg_max_access_size_given_by_arg_p`, `arg_access_size_given_by_type_p`, `arg_copied_to_arg_p`.
  - return/global effects: `returns_arg`, `returns_noalias_p`, `global_memory_read_p`, `global_memory_written_p`, `errno_maybe_written_p`.
  - escape-analysis translation: `arg_eaf_flags`.
  - validation and raw access: `verify`, `get_str`.
- External hooks:
  - `gimple_call_fnspec(const gcall*)`
  - `builtin_fnspec(tree)`

## Control flow

- Construction path:
  - Each non-empty constructor stores the raw string and, in checking builds, immediately calls `verify()` to enforce encoding validity.
- Query path:
  - Callers probe `known_p()` first.
  - Argument-oriented helpers compute the character slot with `arg_idx(i)` and interpret the descriptor alphabet (`x/r/o/w/1..9/.` plus uppercase variants).
  - Several helpers intentionally compose semantics rather than expose raw characters, for example `arg_eaf_flags()` translating the encoded descriptor into GCC escape-analysis flags like `EAF_NO_DIRECT_ESCAPE` and `EAF_NO_INDIRECT_CLOBBER`.
  - Return/global helpers decode the first two characters to answer "returns argument", "malloc-like noalias", const/pure/global-memory, and errno-clobber questions.

## Dependencies

- Requires GCC tree support for the identifier constructor (`TREE_STRING_POINTER`, `TREE_STRING_LENGTH`).
- Uses `flag_checking`, `gcc_checking_assert`, and EAF bit flags from GCC's analysis infrastructure.
- Relies on C library `strlen` for the plain-string constructor.

## Integration points

- Serves as a shared decoding layer for builtin summaries and call statements through `builtin_fnspec` and `gimple_call_fnspec`.
- Encapsulates the attribute-string contract used by optimization passes that care about aliasing, object-size reasoning, escape analysis, or pure/const-like behavior.
- Because it is header-only for most logic, it can be inlined heavily into callers across the middle end.

## Risks

- The string encoding is compact but brittle; malformed or truncated specs can silently misdescribe behavior unless `verify()` catches them in checking builds.
- Several meanings are packed into single characters and uppercase variants; adding new semantics requires keeping parsers, validators, and all producers synchronized.
- `returns_arg` only recognizes `'1'` through `'4'`, so the representation itself constrains how many distinct returned-argument encodings are supported.
- Header-only semantic decoding means behavioral changes here immediately affect many optimizations with little locality.

## Test/build signals

- Constructor-triggered `verify()` under `flag_checking` indicates checking builds are an important validation path.
- The interface is almost entirely inline predicates, so optimization/regression tests for callers are the main way to observe correctness.
- The exported `gimple_call_fnspec` and `builtin_fnspec` declarations signal there is out-of-line producer logic elsewhere that must stay in lockstep with this decoder.
