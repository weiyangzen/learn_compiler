# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/driver.h

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/driver.h`
- Purpose: small SGX driver-wide declarations.
- Important symbols: EINIT retry constants, reserved-mask globals, `sgx_ioctl()`, `sgx_drv_init()`, `sgx_provision_fops`.
- Dependencies/integration: shared by native SGX device code, ioctl handling, and main SGX init.
- Risks/study notes: the retry constants are policy, not hardware limits; all code validating sigstruct/xfrm/misc bits depends on the mask globals initialized in `driver.c`.
