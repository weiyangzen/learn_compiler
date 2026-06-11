# Research: sources/bpf-next/tools/testing/selftests/sgx/test_encl.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/test_encl.c`
Purpose: enclave payload implementing a tiny operation dispatcher that the host invokes after `EENTER`. Important symbols: `encl_buffer`, operation handlers for buffer/address put/get, `do_encl_eaccept()`, `do_encl_emodpe()`, `do_encl_init_tcs_page()`, and `encl_body()`. Dependencies/integration: consumes operation structs from `defines.h`; relies on bootstrap assembly to enter `encl_body`; host tests use it as a control surface for in-enclave SGX2 acceptance and permission changes. Risks: freestanding replacements for `memcpy`/`memset` and inline ENCLU opcodes are intentionally minimal; the `encl_op_array` address arithmetic depends on hidden `__encl_base` semantics and position-independent linking. Study notes: this file defines the enclave-side semantics that host tests probe.
