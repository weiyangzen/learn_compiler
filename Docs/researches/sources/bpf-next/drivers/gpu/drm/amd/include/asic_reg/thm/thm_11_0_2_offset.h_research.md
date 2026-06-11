# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_11_0_2_offset.h

Source group: `group-001554-be12fef1b7ed`
Grouped report: `Docs/researches/groups/group-001554-be12fef1b7ed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_11_0_2_offset.h`
Purpose: compact register-offset map for THM block version `11_0_2`. It only exposes a small subset of registers.

Important symbols/configuration:
- Thermal status/control: `mmTHM_THERMAL_INT_ENA`, `mmTHM_THERMAL_INT_CTRL`, `mmTHM_TCON_THERM_TRIP`.
- Fan/tach: `mmCG_FDO_CTRL0/1/2`, `mmCG_TACH_CTRL`, `mmCG_TACH_STATUS`, `mmCG_THERMAL_STATUS`.
- Aggregate temperature: `mmCG_MULT_THERMAL_STATUS`.
- Power state hook: `mmTHM_BACO_CNTL`.
- Every register also has a `_BASE_IDX`, all set to `0`.

Dependencies:
- Requires a matching shift/mask header to interpret fields.
- Designed for MMIO code that knows the correct register base/address space.

Integration role:
- Provides the address constants needed by higher-level THM/fan control logic for this ASIC stepping.
- The narrow set suggests the associated code path only needs interrupts, thermal trip, temperature aggregation, and fan control.

Risks:
- Sparse coverage: code must not assume this file defines the whole THM block.
- Offset names use `mm...` rather than `reg...`; mixing naming conventions across ASIC generations can cause portability mistakes.

Study notes:
- Offsets are low and compact, unlike the fuller `13_0_2` map.
- `THM_BACO_CNTL` appears here without bit definitions in the provided files, so any field interpretation lies elsewhere.
