# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/log_fixup.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/log_fixup.c`
- Purpose: validates libbpf “fixup” augmentation of verifier logs for CO-RE relocation failures, missing maps, and unresolved kfuncs, including truncation handling.
- Important symbols/config: `bad_core_relo()` varies `log_buf_size` and `TRUNC_*` mode while forcing `BPF_LOG_FIXED`; other helpers selectively autoload `bad_relo_subprog`, `use_missing_map`, and `use_missing_kfunc`.
- Dependencies/integration: relies on `test_log_fixup.skel.h` and direct per-program log-buffer configuration APIs.
- Risks/study notes: assertions distinguish original verifier-log truncation from libbpf-added message patch truncation; good study file for log post-processing semantics, not BPF runtime semantics.
