# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/logging.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/logging.hpp`
Defines convenience logging macros that prepend “At line X in metadata stream” to trace/warn/error messages. It depends on Babeltrace logging and `bt2c::logging.hpp` and is clearly intended for parser/scanner diagnostics where line numbers matter. Integration role is source-location-rich error reporting; no functional logic beyond macro formatting.
