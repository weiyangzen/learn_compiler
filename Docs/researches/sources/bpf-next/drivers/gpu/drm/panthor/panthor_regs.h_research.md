# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_regs.h

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_regs.h`
- Purpose: central register map and bitfield definitions for Panthor GPU, MMU, CSF, MCU, and PWR control blocks.
- Important symbols/configuration:
  - GPU identity/features: `GPU_ID`, `GPU_MMU_FEATURES`, `GPU_FEATURES`, coherence/power/cache control macros.
  - MMU block: `MMU_INT_*`, `AS_TRANSTAB`, `AS_MEMATTR`, `AS_COMMAND`, `AS_FAULTSTATUS`, `AS_TRANSCFG`, and address-space status bits.
  - CSF doorbells and flush IDs: `CSF_GPU_LATEST_FLUSH_ID`, `CSF_DOORBELL(i)`.
  - PWR block: `PWR_STATUS`, `PWR_COMMAND_*`, `PWR_*_PRESENT/READY/PWRTRANS`.
- Dependencies/integration:
  - Shared by MMU, scheduler, power-control, and likely firmware/device code.
  - Encodes hardware ABI; many higher-level decisions are direct translations of these bits.
- Risks:
  - Bitfield macros are hardware-contract critical; any mismatch corrupts programming.
  - Some macros embed semantic assumptions, e.g. domain IDs matching bit positions in `PWR_STATUS`.
- Study notes:
  - This file is the quickest way to decode register accesses throughout Panthor.
  - Distinguish older generic GPU power registers from the newer `PWR_CONTROL` block used in `panthor_pwr.c`.
