# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/debug-info.hpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/debug-info.hpp`
- Purpose: declares the debug-info filter component/iterator entry points and the field-name constants expected in LTTng UST events.
- Important symbols/config: constant field names include `vpid`, `ip`, `baddr`, `crc`, `build_id`, `filename`, `is_pic`, `memsz`, and `path`; exports component init/finalize, supported-MIP query, iterator init/next/seek/finalize.
- Dependencies/integration: consumed by plugin registration and the rest of the debug-info implementation.
- Risks/study notes: the visible API assumes event schemas carry the exact field names above; schema compatibility is validated dynamically in the implementation, not enforced here.
