# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfunc_dynptr_param.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfunc_dynptr_param.c`
Purpose: checks dynptr-parameter kfunc behavior for supported kernels and expected runtime error propagation. Important symbols are `has_pkcs7_kfunc_support()`, the temporary libbpf print hook detecting missing `bpf_verify_pkcs7_signature`, and `verify_success()` attaching a selected program then triggering it through `bpf_prog_get_next_id()`. Dependencies: `test_kfunc_dynptr_param.skel.h` and kernel support for the PKCS7 verification kfunc. Risks/study notes: support detection is string-match based on libbpf diagnostics, so it is somewhat fragile but scoped to a single missing-kfunc case.
