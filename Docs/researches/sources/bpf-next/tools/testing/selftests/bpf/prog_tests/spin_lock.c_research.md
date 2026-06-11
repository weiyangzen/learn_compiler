# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/spin_lock.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/spin_lock.c`
- Purpose: validates successful concurrent execution of a spin-lock-using BPF program and verifier rejection of many invalid lock-ID patterns.
- Important symbols: `spin_lock_fail_tests[]` maps program names to expected verifier regex/string fragments; `test_spin_lock_fail_prog()` enables one autoloaded fail case and checks the captured kernel log; `test_spin_lock_success()` runs one program from four pthreads.
- Dependencies: `test_spin_lock.skel.h`, `test_spin_lock_fail.skel.h`, regex library, `pkt_v4` traffic fixture from test helpers.
- Integration role: split between runtime stress (`bpf_prog_test_run_opts` with repeats) and compile/load-time verifier diagnostics for illegal lock usage across globals, kptrs, map values, and subprogram calls.
- Risks/study notes: verifier-message matching is brittle and partly regex-based; some fail cases are skipped if JIT lacks kfunc support; success coverage checks no shared counter directly, only that repeated runs return success.
