# Research: sources/babeltrace/src/cpp-common/vendor/wise-enum/optional_common.h

Source group: `group-000019-2e89e8b0f443`
Grouped report: `Docs/researches/groups/group-000019-2e89e8b0f443_research.md`

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/optional_common.h`
- Purpose: centralizes the “bad optional access” policy for the vendored wise-enum optional fallback.
- Important symbols/configuration: `WISE_ENUM_NO_EXCEPT` switches behavior between `std::abort()` and throwing `wise_enum::bad_optional_access`; macro `WISE_ENUM_OPTIONAL_BAD_ACCESS` is the call site abstraction.
- Dependencies/integration: exception mode defines `wise_enum::bad_optional_access : std::exception`; included by `optional.h` so all invalid `value()` accesses share one policy.
- Risks: behavior is compile-time global and macro-driven; in no-exception mode failures are process-fatal; macro form hides control flow and can surprise static analysis.
- Study notes: the header is small but important because wise-enum’s API surface changes meaningfully depending on whether exceptions are allowed.
