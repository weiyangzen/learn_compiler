# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_regalloc.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_regalloc.c`
Purpose: tests register allocator and range propagation for pointer arithmetic on map values, including spills, multiple linked regs, and subprog calls. Important symbols: `map_hash_48b`, `struct test_val`, and cases like `regalloc_basic`, `regalloc_and_spill`, `regalloc_after_call`, `regalloc_in_callee`, plus negative variants asserting exact out-of-bounds diagnostics. Dependencies/integration: built around `bpf_map_lookup_elem` and `bpf_get_prandom_u32` in tracepoint programs; validates verifier-side range sharing across registers and call boundaries. Risks/study notes: watch how signed bounds (`s>`, `s<`) constrain offsets into a 48-byte value and how spills/refills must preserve enough bound info to reject offset 48 or 44+8 accesses.
