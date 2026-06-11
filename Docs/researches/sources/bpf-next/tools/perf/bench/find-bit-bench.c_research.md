# Research: sources/bpf-next/tools/perf/bench/find-bit-bench.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/find-bit-bench.c`
- Purpose: compares `for_each_set_bit` traversal against a plain bit-by-bit test loop across varying bitmap sizes and densities.
- Important symbols/configuration: `outer_iterations`, `inner_iterations`, `workload()`, x86 `asm_test_bit()` fallback, and `do_for_each_set_bit()`.
- Dependencies/integration/risks: uses bitmap helpers from kernel-style headers; stats objects are initialized once before the density loop, so timings accumulate across different `set_bits` cases rather than resetting per case.
