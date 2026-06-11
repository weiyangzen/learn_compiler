# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.c

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.c`
Purpose: Vega20 BACO/BAMACO state management implementation. It detects support, reads current BACO state, enters/exits BACO through SMU messages, applies a small register cleanup table on exit, and exposes a VDCI flush workaround.

Important symbols/configuration:
- Static cleanup register script `clean_baco_tbl`.
- Support probe: `vega20_get_bamaco_support()`.
- State read/write: `vega20_baco_get_state()`, `vega20_baco_set_state()`.
- Workaround path: `vega20_baco_apply_vdci_flush_workaround()`.

Dependencies:
- Uses raw and SOC15 register accessors, `soc15_baco_program_registers`, SMU messages from `vega20_ppsmc.h`, and RAS context from `amdgpu_ras.h`.
- Depends on `PHM_PlatformCaps_BACO` being set elsewhere.

Integration role:
- Hardware power-state helper for Vega20, analogous to the BACO hooks referenced from Vega12 hwmgr via a different implementation file.
- Encapsulates ASIC-specific low-power entry/exit sequencing.

Risks:
- Hardware magic values are largely opaque: direct `RREG32(0x17569)` strap test and `0x80000000` in `THM_BACO_CNTL`.
- Behavior changes depending on RAS enablement; the `EnterBaco` parameter differs between normal and RAS-enabled paths.
- Exit path treats failure of `soc15_baco_program_registers()` as `!ret`, which implies unusual success semantics and is easy to misread.

Study notes:
- This file is a good reference for BACO sequencing style: query current state first, delegate actual transition to SMU, then clean up NBIF scratch registers on exit.
