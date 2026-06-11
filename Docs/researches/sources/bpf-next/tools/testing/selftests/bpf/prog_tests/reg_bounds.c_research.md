# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/reg_bounds.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/reg_bounds.c`
- Purpose: large verifier-model validation harness for scalar range propagation, branch-taken reasoning, and cross-domain casting between `u64/u32/s64/s32`.
- Key symbols/config: core abstractions are `enum num_t`, `struct range`, `struct reg_state`, simulation helpers (`range_cast`, `range_refine`, `reg_state_cond`, `sim_case`), verifier-program generator `load_range_cmp_prog()`, and log parsers `parse_reg_state()`/`parse_range_cmp_log()`. It supports crafted, generated, and random cases, with env knobs `SLOW_TESTS`, `REG_BOUNDS_MAX_FAILURE_CNT`, `REG_BOUNDS_RAND_CASE_CNT`, `REG_BOUNDS_RAND_SEED`.
- Dependencies/integration: direct raw-tracepoint BPF instruction synthesis, verifier log parsing, selftest verbosity controls, time/progress reporting, and many exported subtest entrypoints partitioned by init/compare domains.
- Risks/study notes: this is a host-side mathematical oracle plus verifier-log checker, not a normal BPF runtime test. It is state-heavy, intentionally skips two-arc cases it cannot represent precisely, and is the key file for understanding expected verifier scalar-bound semantics.
