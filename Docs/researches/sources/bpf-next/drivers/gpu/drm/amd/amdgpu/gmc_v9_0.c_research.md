# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- Purpose/integration: major SOC15-era GMC implementation spanning Vega through later multi-AID/APU variants. It coordinates GFXHUB/MMHUB/ATHUB/UMC/HDP/RAS/XGMI pieces, configures VM hubs, handles VM and ECC interrupts, chooses memory partitioning behavior, and drives modern TLB invalidation.
- Important symbols/config: large client-ID lookup tables for fault decoding; golden register sequences for MMHUB/ATHUB; `gmc_v9_0_gmc_funcs` adds `override_vm_pte_flags`, memory partition query/request hooks, and `need_reset_on_init`; `gmc_v9_0_flush_gpu_tlb` uses invalidate engines, optional semaphores, and optionally KIQ-backed register waits; DMA mask is 44 or 48 bits depending on GC IP version.
- Dependencies: deep coupling to SOC15 register access helpers, per-IP function tables (`gfxhub_v1_*`, `mmhub_v*`, `athub_v1_0`, `umc_v*`, `hdp_v4_0`, `mca_v3_0`), RAS/XGMI infrastructure, DF/SMUIO/NBIO services, KFD fast-path fault handling, and bitmap-based multi-hub topology.
- Risks/study notes: behavior is highly IP-version-specific and split across many helper IPs. Fault handling has multiple early exits for retry faults, poison/FED cases, SR-IOV, and KFD fast paths. PTE/PDE flag logic is subtle: memory type and snoop bits vary by local/remote VRAM, XGMI topology, APU NUMA locality, and `translate_further`/PDB0 mode. This file is the main place to study modern AMDGPU VM invalidation semantics and memory-partition reset triggers.
