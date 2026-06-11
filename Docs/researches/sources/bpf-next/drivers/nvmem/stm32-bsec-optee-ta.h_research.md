# Research: sources/bpf-next/drivers/nvmem/stm32-bsec-optee-ta.h

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/stm32-bsec-optee-ta.h`
Public interface for the STM32 BSEC OP-TEE transport used by `stm32-romem.c`. It conditionally exposes real prototypes when `CONFIG_NVMEM_STM32_BSEC_OPTEE_TA` is enabled and otherwise provides `-EOPNOTSUPP` stubs, so the caller can compile either way without extra `#ifdef`s. Study note: this header is purely an integration seam; the `lower` parameter in the write API is the policy input that controls which OTP words get lock writes.
