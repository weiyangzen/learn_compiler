# Research: sources/bpftrace/src/btf/compat.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf/compat.cpp`
- Purpose: converts the standalone `bpftrace::btf` type wrappers into legacy bpftrace `SizedType` values.
- Important symbols/configuration: `CompatTypeError`; overload set `getCompatType(...)`; `CompatTypeCache` cycle breaker; `asRecord()` for struct/union conversion.
- Dependencies/integration: bridges the new BTF type system to the older `types.h`/`struct.h` representation used elsewhere in bpftrace.
- Risks: lossy conversions are common: functions/data sections/vars become `void*`, floats become raw buffers, bitfield metadata is dropped, and unions/structs share one offset-based record conversion path.
- Study notes: type tags `"user"`, `"percpu"`, `"rcu"` get special treatment; int8 arrays become strings, matching higher-level BTF behavior.
