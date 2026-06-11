# Research: sources/bpftrace/src/log.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/log.h`
- Purpose: declares logging enums, sink, RAII stream types, ANSI colors, and convenience macros.
- Important symbols: `LOG(type, ...)`, `DISABLE_LOG`, `ENABLE_LOG`; `LogStreamBug` forces `LogType::BUG`.
- Dependencies: standard stream/optional containers.
- Integration role: macro front-end used widely for source-location-preserving diagnostics.
- Risks: `disable()` asserts that `BUG`/`ERROR` cannot be disabled; in release builds that assert may disappear, so misuse could still mutate state if called directly.
- Study notes: macro variants support plain stderr logging, alternate output streams, and source-location/source-context-enriched messages.
