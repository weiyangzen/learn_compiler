# Research: sources/bpftrace/src/ast/dibuilderbpf.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/dibuilderbpf.cpp`
Purpose: generate LLVM debug metadata/BTF-friendly type descriptions for probes, functions, maps, globals, tuples/records, and special aggregate types. Important symbols: `createFunctionDebugInfo`, `createProbeDebugInfo`, cached integer DI types, `GetType`, `GetMapKeyType`, `GetMapFieldInt`, `createMapEntry`, `createGlobalVariable`, `createDebugLocation`. Dependencies/integration: bridges internal `SizedType`/`Struct` to LLVM `DIBuilder`; uses libbpf map types and sanitized BPF program names. Risks/study notes: many branches intentionally diverge from raw LLVM IR representation to match libbpf/BTF expectations; mismatches here become tooling/debug-info ABI bugs rather than compile errors.
