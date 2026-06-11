# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_pm.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_pm.c`
- Purpose: device-local power policy layer translating runtime power mode and DPM decisions into firmware runtime config and hardware DPM operations.
- Key symbols/config: `aie2_pm_set_clk_gating()`, `aie2_pm_set_dpm()`, `aie2_pm_init()`, `aie2_pm_set_mode()`, and `AIE2_CLK_GATING_ENABLE/DISABLE`.
- Dependencies/integration: uses generic runtime PM lock dropping via `amdxdna_pm_resume_get_locked()`, calls per-device `hw_ops.set_dpm`, and applies firmware runtime config through `aie2_runtime_cfg()`.
- Risks/study notes: resume path reuses saved `dpm_level`/`clk_gating` only when `dev_status != AIE2_DEV_UNINIT`; `POWER_MODE_TURBO` is forbidden with active hwctxs, so scheduler/hwctx accounting correctness directly affects user-visible power mode behavior.
