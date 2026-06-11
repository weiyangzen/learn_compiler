# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_default_trusted_ptr.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_default_trusted_ptr.c`
- Purpose: verifies that a specific kfunc returns a default trusted BTF pointer acceptable to another kfunc requiring `KF_TRUSTED_ARGS`.
- Important symbols/config: `test_default_trusted_ptr()` obtains `struct prog_test_member *` from `bpf_kfunc_get_default_trusted_ptr_test()` and passes it to `bpf_kfunc_put_default_trusted_ptr_test()`.
- Dependencies/integration: depends on `bpf_testmod_kfunc.h` test kfuncs and syscall program type.
- Risks/study notes: this is a concise trust-propagation contract test. The returned pointer’s verifier type, not runtime behavior, is the point.
