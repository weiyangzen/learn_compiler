# Research: sources/bpftrace/src/output/json.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/json.cpp`
- Purpose: JSON output backend plus a template-based JSON emitter framework for `Primitive`, `Value`, and special message envelopes.
- Important symbols: `JsonEmitter<>` specializations; `emit_data()` standardizes `{"type","data"}` messages; `JsonOutput::map()` classifies hist/stats/tseries; `runtime_error()` and `printf()` emit structured diagnostic events.
- Dependencies: `output/json.h`, `Primitive`/`Value` model, `RuntimeErrorInfo`, `strerror`.
- Integration role: machine-readable runtime output format for values, maps, tests, benchmarks, warnings, and runtime errors.
- Risks: integer emission intentionally stringifies values that cannot round-trip through double, which preserves data but changes JSON type. String escaping only handles control chars through `\u` for `<= 0x1f`; higher Unicode handling relies on source bytes already being acceptable UTF-8.
- Study notes: histogram JSON intentionally uses closed intervals by subtracting one from upper labels when possible; symbolic primitives emit only numeric payloads in JSON.
