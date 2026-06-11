# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/mdss.xml

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/mdss.xml`
- Purpose: Register database for the top-level Qualcomm MDSS block, separate from sub-blocks like MDP5; captures hardware version, global interrupt status, and UBWC configuration registers.
- Important symbols/config: `MDSS` domain with `HW_VERSION`, `HW_INTR_STATUS`, `UBWC_DEC_HW_VERSION`, `UBWC_STATIC`, `UBWC_CTRL_2`, and `UBWC_PREDICTION_MODE`; `UBWC_STATIC` exposes swizzle, bank spread, highest bank bit, access length, AMSBC, and macrotile mode.
- Dependencies/integration: Uses the same RNN schema/import pattern as other display XMLs; intended to be aggregated via `display/msm.xml`.
- Risks/study notes: Sparse coverage suggests this file is only the MDSS-global subset; consumers needing per-engine programming must combine it with imported block databases.
