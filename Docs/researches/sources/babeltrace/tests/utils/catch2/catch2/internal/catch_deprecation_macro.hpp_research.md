# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_deprecation_macro.hpp

Source group: `group-000044-3832d9af67ed`
Grouped report: `Docs/researches/groups/group-000044-3832d9af67ed_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_deprecation_macro.hpp`
Purpose: wraps `[[deprecated]]` behind `DEPRECATED(msg)` and `CATCH_CONFIG_NO_DEPRECATION_ANNOTATIONS`. Dependency is only `catch_user_config.hpp`; integration role is portable deprecation marking, with the main study note being that annotation emission is globally user-configurable.
