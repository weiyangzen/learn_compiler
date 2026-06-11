# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_6_0_0_offset.h

Source group: `group-001486-118dc6a85491`
Grouped report: `Docs/researches/groups/group-001486-118dc6a85491_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_6_0_0_offset.h`
- Purpose: register offset map for the LSDMA 6.0.0 hardware block at base `0x45000`. It is a pure constant header: each `reg...` macro gives a register offset, and each companion `..._BASE_IDX` is `0`.
- Important symbols: global control/status (`regLSDMA_STATUS_REG`, `STATUS1/2/3/4`, `CNTL`, `CLK_CTRL`, `INT_CNTL`, `POWER_GATING`, `FREEZE`), UTCL1/MMU-facing state (`UTCL1_*`, `PHYSICAL_ADDR_*`), perf/error handling (`ECC_CNTL`, `ERROR_LOG`, `PERFCNT_*`, `EXCEPTION_STATUS`), and PIO debug/copy path registers.
- Queue model: two near-mirrored queue banks, `QUEUE0_*` and `QUEUE1_*`, each with ring-buffer, indirect-buffer, doorbell, preemption, context-status, watermark, and mid-command registers. That symmetry is central to any queue-management code.
- Dependencies/integration: meant to be paired with matching bitfield definitions when programming MMIO registers; consumers need another layer to read/write registers and compose bitfields. This file alone only gives addresses, not layout semantics.
- Integration role: hardware-version-specific contract for AMDGPU/LSDMA code. Selecting the wrong offset header would make MMIO hit the wrong registers even if field packing logic is correct.
- Risks: many offsets differ only slightly, so copy/paste mistakes across queue0/queue1 are easy; register families such as `RB_*`, `IB_*`, `DOORBELL_*`, and `MIDCMD_*` are especially error-prone. The header also embeds generation-specific surface area such as `VF_PIO_STATUS`, `GB_ADDR_CONFIG`, and both PF/VF PIO status paths, so it should not be mixed with 7.0.0 assumptions.
- Study notes: read this as a block map. First locate global control, then UTCL1/error/perf registers, then compare queue0 and queue1 side by side to understand scheduling/preemption flow.
