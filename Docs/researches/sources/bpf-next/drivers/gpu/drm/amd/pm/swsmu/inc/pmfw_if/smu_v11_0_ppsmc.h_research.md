# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_ppsmc.h`
- Purpose: baseline SMU v11.0 PPSMC mailbox definitions.
- Important symbols/config: same standard response codes; command set includes `UseBackupPPTable`, `SetMinDeepSleepDcefclk`, `PrepareMp1ForReset/Shutdown`, debug-data messages, dummy pstate change control, and `PPSMC_GET_AVFS_CURVE` / `PPSMC_GET_OVERDRIVE_CURVE` for `GetVoltageByDpmOverdrive`.
- Dependencies: typedefs `PPSMC_Result` and `PPSMC_Msg` are provided here; otherwise it depends on external table/layout headers.
- Integration role: older v11 host/firmware command ABI, richer in debug and PPTable-management commands than some later narrowed interfaces.
- Risks: naming differs from v11.0.7 (`GetEnabledSmuFeatures*` vs `GetRunningSmuFeatures*`, `RunBtc` vs `RunDcBtc`), so code cannot normalize across v11 subversions casually.
- Study notes: the presence of backup PPTable and explicit shutdown/reset prep suggests earlier firmware exposed more lifecycle control directly over PPSMC.
