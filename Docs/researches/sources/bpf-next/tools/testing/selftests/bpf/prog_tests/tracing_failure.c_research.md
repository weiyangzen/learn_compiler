# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tracing_failure.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tracing_failure.c`
- Purpose: negative-test harness for tracing attach/load failures and verifier/log-message expectations.
- Important symbols: `test_bpf_spin_lock()`, `test_tracing_fail_prog()`, `test_tracing_deny()`, `test_fexit_noreturns()`.
- Dependencies: `tracing_failure.skel.h`, `libbpf_find_vmlinux_btf_id()`, per-program verifier log buffers.
- Integration role: ensures kernel/libbpf reject invalid tracing usages and emit expected diagnostics.
- Risks: string-match assertions on log text can be brittle if kernel wording changes.
- Study notes: there are two styles here: attach-time failure (`test_bpf_spin_lock`) and load-time verifier/log failure (`test_tracing_fail_prog`).
