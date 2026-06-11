# Research: sources/bpf-next/tools/testing/selftests/sgx/defines.h

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/defines.h`
Purpose: shared SGX test definitions for page constants, helper attributes, kernel SGX headers, and enclave operation wire formats passed between host and enclave. Important symbols: `enum encl_op_type`, operation structs like `encl_op_eaccept`, `encl_op_emodpe`, `encl_op_init_tcs_page`, plus imported SGX ABI definitions from x86 kernel headers. Dependencies/integration: used by host loaders, measurers, and enclave payload code to keep operation ABI consistent. Risks/study notes: this is effectively a private RPC ABI between host and enclave; field ordering and sizes must stay exact.
