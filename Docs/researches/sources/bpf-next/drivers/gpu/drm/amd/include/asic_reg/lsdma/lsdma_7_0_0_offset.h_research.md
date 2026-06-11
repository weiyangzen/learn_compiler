# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_offset.h

Source group: `group-001486-118dc6a85491`
Grouped report: `Docs/researches/groups/group-001486-118dc6a85491_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_offset.h`
- Purpose: LSDMA 7.0.0 register offset map for the same `lsdma0_lsdma0dec` block and base `0x45000`. Like the 6.0.0 offset header, it is constant-only and hardware-version-specific.
- Important symbols: the same broad families remain present: microcode/control/status, UTCL1/XNACK/page handling, error/perf/ECC, PIO path, and two mirrored queue banks. Queue0 and queue1 still expose RB/IB/doorbell/preempt/context/midcmd registers.
- Visible generation differences from 6.0.0:
  - `regLSDMA_DCC_CNTL` appears at `0x002d`.
  - `regLSDMA_VF_PIO_STATUS` is absent, and PIO/PF_PIO register placement changes.
  - `GB_ADDR_CONFIG` / `GB_ADDR_CONFIG_READ` are not present in this visible header.
  - Queue register ordering is reshuffled: e.g. `RB_WPTR_POLL_ADDR_*` now precedes `RB_RPTR_ADDR_*`, and doorbell/context/status ranges are packed differently.
- Dependencies/integration: consumers must use this header only with 7.0.0-compatible field definitions and register programming logic. Reusing 6.0.0 assumptions is unsafe because even when names match, offsets can move.
- Integration role: versioned MMIO contract for 7.0.0 ASICs. It preserves the high-level programming model while changing enough addresses that the generation split matters operationally.
- Risks: the lone `regLSDMA_GPU_IOV_VIOLATION_LOG_BASE_IDX` without a corresponding visible register offset stands out as an inconsistency worth checking in adjacent sources. More generally, similar naming across 6.0.0 and 7.0.0 can hide offset drift and missing registers.
- Study notes: compare this file against 6.0.0 by register family, not line-by-line. The fastest way to understand the delta is to inspect which names disappeared, which were added, and which queue/control blocks moved.
