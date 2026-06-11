# Research: sources/bpf-next/tools/testing/selftests/sgx/main.h

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/main.h`
Purpose: shared host-side SGX test declarations for enclave/segment state and entry points. Important symbols: `struct encl_segment`, `struct encl`, `ENCL_HEAP_SIZE_DEFAULT`, externs for embedded signing key bounds, and prototypes for loader/measurer/build functions plus `sgx_enter_enclave()`. Dependencies/integration: central header for `main.c`, `load.c`, and `sigstruct.c`; pulls in SGX structs through prior includes. Risks/study notes: `struct encl` is the core state object; any layout change impacts all SGX helper modules.
