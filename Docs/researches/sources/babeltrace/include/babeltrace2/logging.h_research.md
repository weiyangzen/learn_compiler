# Research: sources/babeltrace/include/babeltrace2/logging.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/logging.h`
- Purpose: public logging-level ABI and runtime control over libbabeltrace2 global logging.
- Important symbols: `bt_logging_level` enum mapped to `logging-defs.h`; `bt_logging_set_global_level()`, `bt_logging_get_global_level()`, `bt_logging_get_minimal_level()`.
- Dependencies: `babeltrace2/logging-defs.h`.
- Integration role: controls library-wide internal logging, while explicitly not controlling component-instance logging, query-executor logging, or MIP-negotiation operation logging.
- Risks: runtime global level cannot enable statements compiled out by the build-time minimal level. The docs repeatedly warn that component/query logging is configured elsewhere, so assuming one knob controls all logging would be a design mistake.
- Study notes: this header is small but important for understanding the logging split: global lib logging here, per-query logging in `query-executor.h`, and per-operation logging parameters in other APIs.
