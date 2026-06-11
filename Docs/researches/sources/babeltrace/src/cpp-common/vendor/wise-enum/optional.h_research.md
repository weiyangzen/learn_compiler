# Research: sources/babeltrace/src/cpp-common/vendor/wise-enum/optional.h

Source group: `group-000019-2e89e8b0f443`
Grouped report: `Docs/researches/groups/group-000019-2e89e8b0f443_research.md`

## `sources/babeltrace/src/cpp-common/vendor/wise-enum/optional.h`
- Purpose: minimal `optional` implementation for enum types only, meant to be forward-compatible with a subset of `std::optional` APIs.
- Important symbols: `wise_enum::optional<T>`, `operator*`, `operator bool`, `has_value()`, `value()`, `value_or()`, `reset()`, plus defaulted copy/move operations.
- Dependencies/integration: includes `optional_common.h` for bad-access behavior and uses `std::is_enum`; in pre-C++17 builds this becomes the backing `optional_type<T>` used by wise-enum parsing APIs.
- Risks: `T m_t` is present even when inactive, so dereference/value access is only safe when `m_active` is true; `value_or()` returns by value and may copy; no emplacement, comparison, or monadic API; only enum types are accepted by `static_assert`.
- Study notes: this is intentionally narrow, not a general-purpose optional. Its main role is supporting `wise_enum::from_string()` on older standards.
