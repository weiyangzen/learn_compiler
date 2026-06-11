# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/ioctl.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/ioctl.c`
- Purpose: implements the native SGX enclave ioctl state machine: create, add pages, init, provision, and SGX2 runtime page modifications/removals.
- Important symbols: `sgx_encl_grow()/shrink()`, `sgx_ioc_enclave_create()`, `sgx_ioc_enclave_add_pages()`, `sgx_ioc_enclave_init()`, `sgx_ioc_enclave_provision()`, `sgx_ioc_enclave_restrict_permissions()`, `sgx_ioc_enclave_modify_types()`, `sgx_ioc_enclave_remove_pages()`, dispatcher `sgx_ioctl()`.
- Dependencies/integration: uses `encls.h`, EPC allocator/reclaimer, backing storage, and per-enclave mutexing; reports partial progress through userspace `count`/`result` fields.
- Risks/study notes: many operations are multi-step and intentionally partially complete on interruption; SGX2 flows release `encl->lock` to zap PTEs and then resume, so state transitions are carefully staged; `EINIT` retry logic treats `SGX_UNMASKED_EVENT` specially.
