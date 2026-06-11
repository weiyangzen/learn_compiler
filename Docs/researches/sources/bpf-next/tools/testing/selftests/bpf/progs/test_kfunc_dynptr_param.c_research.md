# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_kfunc_dynptr_param.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_kfunc_dynptr_param.c`
Verifier/kfunc parameter-validation test for dynptr arguments, plus one runtime case that passes an invalidly initialized dynptr to `bpf_verify_pkcs7_signature()`. Important symbols are the ringbuf and array maps, the failure-annotated `not_valid_dynptr`/`not_ptr_to_stack` programs, and `dynptr_data_null()` using `bpf_lookup_system_key()` and `bpf_key_put()`. It integrates as dynptr provenance and initialization enforcement coverage.
