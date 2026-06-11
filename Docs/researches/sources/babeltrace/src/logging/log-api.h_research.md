# Research: sources/babeltrace/src/logging/log-api.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/logging/log-api.h`
Defines log levels, runtime/build-time enablement macros, public write functions, environment-driven log-level initialization, and the macro front-end that captures file/function/line. `BT_LOG_MINIMAL_LEVEL` is mandatory at build time, while `BT_LOG_ON_CUR_LVL()` handles runtime filtering. Integration note: this header is the core contract underneath both `log.h` and component-specific logging wrappers.
