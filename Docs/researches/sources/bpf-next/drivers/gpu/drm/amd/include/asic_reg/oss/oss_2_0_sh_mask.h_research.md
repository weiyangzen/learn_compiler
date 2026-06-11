# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_0_sh_mask.h

Source group: `group-001512-4920b0a0eb3d`
Grouped report: `Docs/researches/groups/group-001512-4920b0a0eb3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_0_sh_mask.h`
- Purpose: field mask/shift definitions for OSS 2.0 registers. This is the semantic companion to `oss_2_0_d.h`.
- Important symbols: new, substantive decode coverage exists for `IH_VMID_*_LUT`, `SEM_STATUS`, `SEM_CHICKEN_BITS`, `SRBM_GFX_CNTL` with `PIPEID/MEID/VMID/QUEUEID`, `SDMA0_*`/`SDMA1_*` control and ring fields, and extensive `XDMA_*` master/slave/pipe/channel fields. `HDP_*`, `IH_*`, and `SRBM_*` definitions are also richer than in 1.0.
- Dependencies/configuration: relies on address definitions from `oss_2_0_d.h`. The consistent macro scheme supports common register helpers/macros for field packing/unpacking.
- Integration role: this header is what makes OSS 2.0 programmable at field granularity: VMID-to-PASID LUT setup, SDMA ring/IB/context control, doorbells, urgent thresholds, XDMA transfer scheduling, HDP/XDP P2P handling, and reset/status inspection.
- Risks: many fields directly influence reset, clock gating, power gating, VM/security routing, and DMA queue execution; incorrect composition would be severe. The file mixes fully documented fields with many `RESERVED` entries, so cross-version copy/paste is dangerous. Doorbell, VMID, and address-base fields deserve extra care because they cross engine and memory-management boundaries.
- Study notes: this header is the most behaviorally informative file in the set. For study, the highest-value areas are `IH_*` for interrupt-ring semantics, `SRBM_*` for block selection/reset/status, `SDMA{0,1}_*` for queue execution, and `XDMA_*`/`HDP_XDP_*` for peer/remote-memory paths.
