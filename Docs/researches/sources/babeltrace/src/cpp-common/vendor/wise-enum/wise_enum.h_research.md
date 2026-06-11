# Research: sources/babeltrace/src/cpp-common/vendor/wise-enum/wise_enum.h

Source group: `group-000019-2e89e8b0f443`
Grouped report: `Docs/researches/groups/group-000019-2e89e8b0f443_research.md`

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/wise_enum.h`
- Purpose: public front door for wise-enum, exposing macros to declare/adapt enums and helper APIs to convert between enum values and names.
- Important symbols: `WISE_ENUM`, `WISE_ENUM_CLASS`, `WISE_ENUM_MEMBER`, `WISE_ENUM_CLASS_MEMBER`, `WISE_ENUM_ADAPT`; runtime helpers `to_string()`, `from_string()`, `enumerators<T>`, `is_wise_enum`.
- Dependencies/integration: pulls in `wise_enum_detail.h` and generated macro tables from `wise_enum_generated.h`; uses `optional_type<T>` and `string_type` selected in the detail header.
- Integration role: gives repository code reflection-like enum metadata without external codegen, supporting string conversion and enumerator iteration.
- Risks: `from_string()` performs a linear search through `enumerators<T>::range`; correctness depends on macro expansion generating the expected ADL hooks; return on unmatched `to_string()` is `{}` rather than an error.
- Study notes: `enumerators<T>::range` is the core generated metadata array; `from_string()` is a thin wrapper over that array plus `detail::compare()`.
