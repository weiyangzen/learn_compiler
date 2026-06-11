# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_10_0_offset.h

Source group: `group-001553-b4c7c7e279a5`
Grouped report: `Docs/researches/groups/group-001553-b4c7c7e279a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_10_0_offset.h`
- Purpose: MMIO offset map for the THM 10.0 block.
- Important symbols/configuration:
  - Declares THM base address comment `0x59800`.
  - Thermal control and interrupt registers: `mmTHM_TCON_*`, `mmTHM_CTF_DELAY`, `mmTHM_GPIO_PROCHOT_CTRL`, `mmTHM_THERMAL_INT_*`.
  - Large TMON0 window: `mmTHM_TMON0_RDIL0..15_DATA`, `mmTHM_TMON0_RDIR0..15_DATA`, `mmTHM_TMON0_INT_DATA`, `mmTHM_TMON0_CTRL`, `mmTHM_TMON0_CTRL2`, `mmTHM_TMON0_DEBUG`.
  - Die/software temperature and config registers: `mmTHM_DIE1_TEMP`, `mmTHM_DIE2_TEMP`, `mmTHM_DIE3_TEMP`, `mmTHM_SW_TEMP`, `mmTHM_TMON_CONFIG*`, `mmTHM_TMON0_COEFF`.
  - Sideband interfaces and SMBus/SBRMI block: `mmSMUSBI_*`, `mmSBTSI_REMOTE_TEMP`, `mmSBRMI_*`, `mmSMBUS_*`.
  - Four remote-monitor apertures: `mmTHM_TMON0_REMOTE_START..END` through `mmTHM_TMON3_REMOTE_START..END`.
- Dependencies: intended to be combined with THM field/default headers and generic MMIO access helpers.
- Integration role: register-address ABI for the GPU thermal subsystem, including thermal sensing, throttling/interrupts, remote sensor capture, and embedded SMBus/SBRMI support.
- Risks:
  - The file mixes several logical sub-blocks under one address map; code review should track whether a caller is touching thermal control, SBI, SMBus, or remote monitor space.
  - Dense contiguous windows (`REMOTE_START..END`) are likely used by loops; off-by-one mistakes would be easy.
  - All `BASE_IDX` values are zero, so multi-instance handling is not encoded here.
- Study notes:
  - The layout is clustered: low offsets for core thermal control, mid-range for config/SBI/SMBus, high ranges for remote monitor buffers.
  - The contiguous remote ranges (`0x0100..0x01ff`) are especially important when reading code that bulk-dumps or scans thermal samples.
