# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verifier_log.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verifier_log.c`
- Purpose: exhaustive verifier-log behavior test for both program load and BTF load paths, especially fixed vs rolling logs, truncation, and `log_true_size`.
- Important symbols/config: `logs` places guard buffers around `buf`; `verif_log_subtest()` loads one skeleton program, captures a reference verifier log, then iterates every smaller buffer size in rolling and fixed modes; `verif_btf_log_subtest()` mirrors the same logic for `bpf_btf_load()`.
- Dependencies/integration: uses libbpf `bpf_prog_load_opts`, `bpf_btf_load_opts`, dynamic in-memory BTF creation via `libbpf/btf.h`, and `test_log_buf.skel.h` to supply good/bad programs.
- Risks/study notes: the test is intentionally ABI-sensitive around `-ENOSPC`, NUL termination, untouched tail bytes, and equality of fixed/rolling `log_true_size`; it also mutates a raw `btf_type.size` to fabricate invalid BTF.
