# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_test_no_cfi.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_test_no_cfi.c`
- **Purpose:** Negative/edge-case test for `register_bpf_struct_ops` CFI-stub requirements.
- **Key symbols/config:** `struct bpf_test_no_cfi_ops`, dummy verifier/reg hooks, `__test_no_cif_ops` stubs, `test_no_cif_ops` struct_ops descriptor.
- **Dependencies/integration/risk notes:** Init intentionally expects first registration to fail without `cfi_stubs`, then retries after populating `cfi_stubs`. Useful for studying struct_ops registration validation paths.
