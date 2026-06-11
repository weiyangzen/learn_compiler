# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/scanner-symbols.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/scanner-symbols.hpp`
Preprocessor renaming layer for flex scanner globals/functions, mapping generic `yy*` symbols to `bt_yy*`. This is binary/tooling relevant because it prevents symbol collisions when multiple lexers coexist in the same build or binary. Study note: there is no logic here, but build correctness depends on this header being applied consistently to scanner-generated sources.
