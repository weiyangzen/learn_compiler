# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfunc_call.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfunc_call.c`
Purpose: large matrix test for kfunc call success/failure across TC and syscall contexts, plus subprogram, light skeleton, and destructive-kfunc capability gating. Important structures are `enum kfunc_test_type`, `struct kfunc_test_params`, `kfunc_tests[]`, `verify_success()`, `verify_fail()`, and `test_destructive()` using `CAP_SYS_BOOT`. Dependencies: several skeletons, verifier log capture via `bpf_object_open_opts`, `pkt_v4`, and capability helpers. Risks/study notes: this file is both verifier and runtime coverage; failure cases split between load-time rejection and runtime errno, with expected verifier substrings as the main oracle.
