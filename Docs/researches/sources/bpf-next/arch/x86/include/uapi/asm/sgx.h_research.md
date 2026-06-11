# Research: sources/bpf-next/arch/x86/include/uapi/asm/sgx.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/sgx.h`
Purpose: SGX userspace ABI for enclave lifecycle ioctls and vDSO enclave entry context. Important symbols: `SGX_IOC_*`, `struct sgx_enclave_{create,add_pages,init,...}`, `struct sgx_enclave_run`, `sgx_enclave_user_handler_t`, `vdso_sgx_enter_enclave_t`. Dependencies/integration: bridges userspace runtimes to SGX driver and vDSO entry helper. Risks/study notes: comments document nuanced control-flow/ABI caveats around `__vdso_sgx_enter_enclave()` and enclave exits; reserved fields should remain untouched.
