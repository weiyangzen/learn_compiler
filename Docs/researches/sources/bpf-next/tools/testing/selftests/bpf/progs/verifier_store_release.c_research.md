# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_store_release.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_store_release.c`
Purpose: verifier and codegen coverage for atomic store-release instructions across widths, pointer classes, alignment, register validity, and pointer leakage effects. Important symbols: `CAN_USE_LOAD_ACQ_STORE_REL` gate, inline `BPF_ATOMIC_OP(..., BPF_STORE_REL, ...)` encodings, `map_hash_8b`, and negative tests for ctx/pkt/flow_keys/sock destinations. Dependencies/integration: depends on JIT/compiler support for acquire/release atomics and uses both stack and map-value destinations. Risks/study notes: the key contracts are destination pointer class restrictions, normal stack alignment rules, and the fact that store-release still participates in pointer-leak checking when writing pointer values into stack or map memory.
