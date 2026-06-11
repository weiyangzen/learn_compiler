# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega12_ppsmc.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega12_ppsmc.h`
Purpose: Vega12 SMU message protocol header.

Important symbols/configuration:
- `SMU_UCODE_VERSION 0x00270a00` marks the firmware line expected by this driver.
- Message IDs focus on split feature masks (`Low`/`High`), table transfer, DPM min/max by frequency, PCIe override, power-source notifications, GFXOFF, ACG, serial reads, and RPM/fan/thermal controls.
- `PPSMC_Result` and `PPSMC_Msg` define reply/request types.

Dependencies:
- Works in tandem with `vega12/smu9_driver_if.h`; many messages act on tables/structures defined there.

Integration role:
- Driver-side SMU manager sends these message IDs after staging data structures in DRAM or when applying runtime policy changes.

Risks:
- Feature control is split across low/high masks; callers must manage 64-bit feature state coherently.
- Message numbering is similar to Vega20 but not guaranteed identical in semantics; per-ASIC header selection matters.

Study notes:
- This header and the Vega12 driver-interface header together form the complete control/data plane for Vega12.
