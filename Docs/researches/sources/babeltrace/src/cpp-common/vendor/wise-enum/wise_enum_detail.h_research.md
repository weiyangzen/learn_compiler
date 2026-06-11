# Research: sources/babeltrace/src/cpp-common/vendor/wise-enum/wise_enum_detail.h

Source group: `group-000019-2e89e8b0f443`
Grouped report: `Docs/researches/groups/group-000019-2e89e8b0f443_research.md`

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/wise_enum_detail.h`
- Purpose: implementation backbone for wise-enum: compatibility typedefs, type detection, string comparison helpers, and the preprocessor machinery that expands the user-facing macros.
- Important symbols/configuration: `optional_type<T>` selection (`std::optional` vs vendored fallback), `string_type` selection (`std::string_view` vs `const char *`), `WISE_ENUM_CONSTEXPR_14`, `detail::value_and_name<T>`, `detail::Tag<T>`, `detail::is_wise_enum`, `detail::compare()`.
- Macro machinery: token concatenation, parenthesis detection, storage-type extraction, enumerator initializer handling, array/switch generation, and the `WISE_ENUM_IMPL*` family that emits both the enum definition and metadata functions.
- Dependencies/integration: relies on `wise_enum_generated.h` for argument counting and repeated macro expansion; generated functions are `wise_enum_detail_array()` and `wise_enum_detail_to_string()`, found later via ADL/tag dispatch.
- Risks: macro metaprogramming is brittle and compiler-sensitive; the detection trick treats absence of generated metadata as “not a wise enum”; in pre-C++17 mode string comparison falls back to custom `strcmp` on `const char *`.
- Study notes: understanding this header is key to the library: the public API is small, but almost all behavior comes from the metadata functions synthesized here.
