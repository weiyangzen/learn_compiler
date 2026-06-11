# Research: sources/bpf-next/tools/testing/selftests/sgx/test_encl_bootstrap.S

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/test_encl_bootstrap.S`
Purpose: bootstrap code and static enclave layout, including two initial TCS pages, SSA pages, stacks, and the `EEXIT` return path. Important symbols: `.section ".tcs"`, `encl_entry`, `encl_dyn_entry`, `encl_entry_core`, `encl_ssa_tcs1/2`, `encl_stack`, and `ENCLU` macro. Dependencies/integration: linked into `test_encl.elf`; `main.c` assumes two hardcoded TCS pages and later creates dynamic TCS pages compatible with `encl_dyn_entry`. Risks/study notes: the file hard-codes enclave memory layout and stack derivation from `%rbx`; any linker/layout drift breaks host assumptions in tests like `tcs_entry` and `tcs_create`.
