# Research: sources/bpf-next/tools/perf/tests/workloads/code_with_type.rs

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/workloads/code_with_type.rs`
Purpose: Rust workload body intended to surface data type information in profiling output by operating on a named `Buf` struct containing integer and `String` fields. Important symbols are `Buf` and exported `#[no_mangle] pub extern "C" fn test_rs(count: u32)`; integration is direct FFI from the C harness. Risk/study notes: `data2` is initialized but otherwise unused, so the value is mainly there to create a richer type layout for profiling rather than meaningful business logic.
