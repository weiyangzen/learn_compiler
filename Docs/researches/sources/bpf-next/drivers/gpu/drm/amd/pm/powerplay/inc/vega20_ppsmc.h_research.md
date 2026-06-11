# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega20_ppsmc.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega20_ppsmc.h`
Purpose: Vega20 SMU protocol definition, closely related to Vega12 but with later message additions.

Important symbols/configuration:
- Same general response code set as Vega12.
- Message IDs include Vega20-specific controls like `SetXgmiMode`, `RunAfllBtc`, `ExitBaco`, MP1 reset/shutdown prep, multi-GPU fan boost limit, AVFS voltage query, VDCI BACO workaround, and `DFCstateControl`.
- `PPSMC_Result`/`PPSMC_Msg` are widened to `uint32_t`.

Dependencies:
- Standalone protocol header.

Integration role:
- Backend code for Vega20 uses this numeric protocol to control firmware-managed clocks/power/features and retrieve debug/voltage data.

Risks:
- Type-width change from 16-bit/`int` to 32-bit is easy to overlook in generic helpers.
- One legacy message is commented out (`GfxDeviceDriverReset`), which hints at protocol churn across firmware versions.

Study notes:
- Compare directly against Vega12 when tracing cross-generation differences; most core message meanings persist, but later ASIC controls are added near the tail.
