# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_14_0_2_offset.h

Source group: `group-001555-9732d594ff6b`
Grouped report: `Docs/researches/groups/group-001555-9732d594ff6b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_14_0_2_offset.h`

Purpose: register offset table for THM `14.0.2`. Unlike the mask headers, this file maps symbolic register names to word offsets within the block, with the block base noted as `0x59800`.

Important symbols/configuration:
- Every register has `regNAME` and `regNAME_BASE_IDX`; all visible `BASE_IDX` values are `0`.
- Thermal/core control region: `regTHM_TCON_*`, `regTHM_SW_TEMP`, `regCG_*`, `regXTAL_CNTL`, `regTHM_PWRMGT`.
- Local thermal state: `regTHM_TCON_LOCAL2`..`regTHM_TCON_LOCAL15`.
- BACO sequencing/control: `regTHM_BACO_CNTL`, `regTHM_BACO_TIMING0/1/2`, `regTHM_BACO_TIMING`.
- Sideband/SMBus/RMI: `regSMUSBI_*`, `regSBTSI_REMOTE_TEMP`, `regSBRMI_*`, `regSMBUS_*`, `regSMBUS_BACO_ADDR_RANGE*`.

Dependencies:
- Intended to pair with the same-version mask header for field extraction/insertion.
- Consumers must add these offsets to the documented base address or block-specific base chosen elsewhere.

Integration role:
- This is the address map used by driver MMIO accessors. It defines which registers exist for this ASIC revision and exposes visible register numbering gaps as part of the hardware layout.

Risks:
- Gaps are significant and likely intentional (`0x002a` to `0x002d`, `0x0164` to `0x0166`, etc.); code must not assume contiguous register ranges.
- The presence of only `LOCAL2`..`LOCAL15` in this map means shared code cannot assume `LOCAL0/1` exist for this revision.
- `BASE_IDX` is uniform here, but callers should not hardcode that assumption if they share infrastructure with other blocks.

Study notes:
- This file is narrower than the older `13.0.2` mask surface: no visible `TMON` per-lane data offsets appear here.
- BACO and SMUSBI/SMBus regions are first-class in this revision and deserve attention when tracing power-state code.
