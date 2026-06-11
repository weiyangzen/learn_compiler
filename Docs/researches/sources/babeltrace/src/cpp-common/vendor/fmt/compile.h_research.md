# Research: sources/babeltrace/src/cpp-common/vendor/fmt/compile.h

Source group: `group-000016-20b51d6dbfa6`
Grouped report: `Docs/researches/groups/group-000016-20b51d6dbfa6_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/compile.h`
- Purpose: compile-time format-string compilation layer for `fmt`, turning eligible literals into small formatter objects and bypassing runtime parsing.
- Important symbols/configuration:
  - `compiled_string`, `is_compiled_string`.
  - `FMT_COMPILE(s)`: expands to compile-time compiled string only when `constexpr if` and return-type deduction are available; otherwise falls back to `FMT_STRING`.
  - `operator""_cf`: C++20 literal path gated by `FMT_USE_NONTYPE_TEMPLATE_ARGS`.
  - `detail::type_list`, `get<N>`, `get_type`, `get_arg_index_by_name(...)`: template metaprogramming support for argument lookup.
  - Compiled AST node types: `text`, `code_unit`, `field`, `runtime_named_field`, `spec_field`, `concat`, `unknown_format`.
  - Parser/compiler path: `compile_format_string`, `parse_tail`, `parse_specs`, `parse_arg_id`, `parse_replacement_field_then_tail`.
  - Public compiled entry points: overloads of `format`, `format_to`, `format_to_n`, `formatted_size`, `print`, `static_format_result`, `FMT_STATIC_FORMAT`.
- Dependencies: built on `format.h` parsing and formatting primitives such as `formatter<T>`, `compile_parse_context`, `basic_format_context`, `basic_string_view`, named-arg traits, `make_format_args`, `format_error`, and buffer helpers.
- Integration role: performance-oriented front-end sitting above ordinary `fmt::format`; when compile-time analysis succeeds it emits direct formatting code, otherwise explicitly falls back to runtime formatting for unsupported constructs.
- Risks:
  - Heavy template recursion and constexpr parsing can increase compile times and diagnostics complexity.
  - Unsupported named-arg-with-spec cases intentionally degrade to `unknown_format`, so performance depends on format-string shape.
  - Manual/automatic indexing transitions are guarded by `static_assert`; call sites can fail compilation instead of falling back.
  - Some branches depend on feature-test macros, so behavior differs by compiler/language mode.
- Study notes: read the node types first, then `compile_format_string`, then the public `format(const S&, ...)` overload that selects compiled vs fallback behavior.
