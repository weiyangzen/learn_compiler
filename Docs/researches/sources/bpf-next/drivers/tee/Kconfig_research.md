# Research: sources/bpf-next/drivers/tee/Kconfig

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/Kconfig`
- Purpose: top-level Kconfig for the generic TEE subsystem.
- Important symbols/config: `CONFIG_TEE` depends on ARM SMCCC, COMPILE_TEST, or AMD CPU support; selects `CRYPTO_LIB_SHA1`, `DMA_SHARED_BUFFER`, `GENERIC_ALLOCATOR`; enables `TEE_DMABUF_HEAPS` when DMA heap prerequisites exist; includes provider sub-Kconfigs.
- Dependencies: architecture and DMA-buf capabilities.
- Integration role: central feature gate for all TEE client/provider drivers.
- Risks: enabling `TEE` pulls in shared infrastructure even if only one backend is used.
- Study notes: useful for understanding why AMDTEE can build on x86 while OP-TEE is ARM-focused.
