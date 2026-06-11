# Research: sources/bpf-next/drivers/firmware/qcom/qcom_tzmem.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/qcom_tzmem.c`
- Purpose: allocator for TrustZone-shareable memory, with optional SHM Bridge tagging/registration.
- Important symbols: `struct qcom_tzmem_pool`, `struct qcom_tzmem_area`, `struct qcom_tzmem_chunk`, `qcom_tzmem_pool_new/free`, `qcom_tzmem_alloc/free`, `qcom_tzmem_to_phys`, `qcom_tzmem_enable`, SHM Bridge helpers behind `CONFIG_QCOM_TZMEM_MODE_SHMBRIDGE`.
- Dependencies/integration: built on coherent DMA allocations, `gen_pool`, a global radix tree mapping virtual allocations to pool/chunk metadata, and optionally SCM SHM Bridge calls.
- Behavior: pools can be static, multiplicative-growth, or on-demand. Each area is DMA-coherent and optionally registered as an SHM Bridge region. Allocations are page-aligned and tracked globally so callers can recover physical addresses later.
- Risks: `qcom_tzmem_dev` is global and single-instance; `qcom_tzmem_to_phys()` linearly scans tracked chunks; freeing a pool with live chunks only warns. SHM Bridge mode has an explicit machine blacklist, so allocator semantics vary by config and platform.
- Study notes: this allocator is not generic kernel memory; it encodes TrustZone sharing constraints and is tightly coupled to the SCM driver lifecycle.
