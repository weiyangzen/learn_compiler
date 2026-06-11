# Research: sources/babeltrace/tests/lib/conds/utils.cpp

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/lib/conds/utils.cpp`
- Purpose: shared implementation for condition-trigger programs: trigger listing, name uniqueness checking, crash-path setup, and dispatch.
- Key symbols/config: `CondTrigger` constructor prefixes `pre:`/`post:` in `condId` and builds stable trigger names; `SimpleCondTrigger` stores a callable; `disableCoreDumps()` uses `setrlimit`; `listCondTriggers()` emits JSON; `condMain()` supports `list` and `run`, unsets `BABELTRACE_EXEC_ON_ABORT`, disables core dumps, finds trigger by name, and invokes it.
- Dependencies/integration/risks: depends on `fmt`, `glib`, `nlohmann::json`, `babeltrace2`, and optional `setrlimit`. Important integration role: makes crash-based tests machine-readable and CI-friendly by suppressing custom abort hooks and core dumps.
