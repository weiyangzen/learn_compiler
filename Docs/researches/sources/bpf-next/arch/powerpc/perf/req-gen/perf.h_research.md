# Research: sources/bpf-next/arch/powerpc/perf/req-gen/perf.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/req-gen/perf.h`
Purpose: main generator for perf-facing request ABI: request enums, BE-typed structs, offset assertions, PMU event attributes, and event attribute arrays from a declarative request file.
Key symbols/config: compile-time requirements `REQUEST_FILE/NAME_LOWER/NAME_UPPER`, BE type mapping macros, multi-pass `REQUEST_`/`__field_`/`__count_`/`__array_` expansions, `*_assert_offsets_correct()`, `hv_gpci_event_attrs_v6`, `hv_gpci_event_attrs`.
Dependencies/integration: depends on perf sysfs attribute macros, `COUNTER_INFO_VERSION_CURRENT`, and request definition files that use the request-generator protocol.
Risks/study notes: this is ABI-sensitive metaprogramming; field offsets are verified with `BUILD_BUG_ON`, only `__count` fields become sysfs event attributes, and versioned event-array generation explicitly drops deprecated events for counter-info >= 0x8.
