# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/parser-wrap.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/parser-wrap.hpp`
Thin wrapper around the generated parser header that controls `YYDEBUG` based on `BT_LOG_ENABLED_TRACE`. Its purpose is build/config hygiene: include the generated parser with the right debug declaration shape without scattering `YYDEBUG` policy elsewhere. Integration role is parser configuration glue, not runtime logic.
