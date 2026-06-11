# Research: sources/babeltrace/src/plugins/ctf/plugin.cpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/ctf/plugin.cpp`
- Purpose: registers the `ctf` Babeltrace plugin and its component classes.
- Important symbols/config: exports plugin metadata (`BT_PLUGIN`, description, author, license, version `2.1.0`) and registers three components: `ctf.fs` source, `ctf.fs` sink, and `ctf.lttng-live` source.
- Dependencies/integration: binds plugin entry points to implementation functions from `fs-sink/fs-sink.hpp`, `fs-src/fs.hpp`, and `lttng-live/lttng-live.hpp`; `#ifndef BT_BUILT_IN_PLUGINS` controls whether a module entry symbol is emitted.
- Risks/study notes: this file is thin but ABI-significant because the macro-declared component names/IDs are the externally visible plugin contract.
