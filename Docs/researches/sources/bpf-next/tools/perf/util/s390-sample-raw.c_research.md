# Research: sources/bpf-next/tools/perf/util/s390-sample-raw.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/s390-sample-raw.c`
- Purpose: s390-specific pretty-printer/validator for raw sample payloads from CPU counter-set and PAI events when dump mode is enabled.
- Important symbols: validators `s390_cpumcfdg_testctr()` and `s390_pai_all_test()`, dumpers `s390_cpumcfdg_dump()`, `s390_pai_all_dump()`, counter naming cache via `get_counter_name()`, and entrypoint `evlist__s390_sample_raw()`.
- Dependencies/config: depends on s390 kernel ABI headers, PMU enumeration APIs, hashmap caching, sample/event structures, and endian helpers.
- Integration role: architecture hook invoked from generic sample-raw dispatch to render opaque raw payloads into readable counter/value output.
- Risks: counter-name cache is static and tied to one PMU pointer; no synchronization; raw validation is heuristic and padding-aware; name lookup depends on PMU event strings containing `event=%x`.
- Study notes: PAI raw payload is decoded as repeated packed `{u16 event_nr, u64 value}` pairs, distinct from counter-set/trailer stream format.
