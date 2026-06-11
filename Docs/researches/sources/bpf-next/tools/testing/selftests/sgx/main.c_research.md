# Research: sources/bpf-next/tools/testing/selftests/sgx/main.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/main.c`
Purpose: top-level SGX kselftest suite covering enclave entry, vDSO lookup, oversubscription, EPCM/PTE permission mismatches, SGX2 augment/remove/trim/type changes, TCS creation, and resume/AEX flows. Important symbols: global `vdso_sgx_enter_enclave`, vDSO ELF-symbol walkers, fixture `enclave`, helper `setup_test_encl()`, `ENCL_CALL`/`EXPECT_EEXIT` macros, and many tests around `SGX_IOC_ENCLAVE_*`. Dependencies/integration: ties together `load.c`, `sigstruct.c`, `call.S`, `test_encl.elf`, `/dev/sgx_enclave`, CPUID SGX feature detection, and kselftest harness macros. Risks: heavily dependent on SGX1/SGX2 hardware, kernel ioctl support, vDSO symbol presence, and exact enclave layout; many assertions encode architectural expectations like error codes and TCS placement. Study notes: the file is best read as host-driven scenarios over a tiny enclave RPC model defined in `defines.h`/`test_encl.c`.
