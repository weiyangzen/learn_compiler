# Research: sources/babeltrace/src/cpp-common/bt2/exc.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/exc.hpp`
- Purpose: namespace-local exception vocabulary for the bt2 wrapper layer.
- Important symbols: aliases `Error`, `OverflowError`, `MemoryError`, `TryAgain`, and custom `UnknownObject`.
- Dependencies: almost entirely delegates to `cpp-common/bt2c/exc.hpp`.
- Integration role: all higher-level wrapper headers throw these types when mapping libbabeltrace2 status codes or default query behavior.
- Risks: `UnknownObject` carries no payload, so diagnostics must come from surrounding context or thread-local error state.
- Study notes: this file is intentionally minimal; it standardizes exception names so the rest of the wrapper layer can read naturally.
