# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_discrete.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_discrete.h`
Purpose: earlier SMU7 discrete packed ABI header, defining soft registers, DPM levels, ACPI/ULV state, MC timing/register tables, fan data, and PM fuses for a pre-SMU72 layout.

Important symbols/configuration: `SMU7_SoftRegisters`; per-rail voltage table structs instead of packed voltage encoding; `SMU7_Discrete_DpmTable` with explicit `VddcLevel`/`VddciLevel`/`MvddLevel` arrays and multimedia interval fields; `SMU7_Discrete_PMFuses`; classic `BAPMTI_R/RC` thermal matrices. Naming is older and shorter (`UpH`, `DownH`, `DownT`, `FpsHighT`, `LowSclkInterruptT`).

Dependencies/integration role: depends on `smu7.h`. It appears to be the baseline discrete power table before later generation-specific headers split out richer common/discrete layers.

Risks: field abbreviations make semantics harder to audit; older naming and layout differ subtly from later `smu71+` headers, so cross-generation copy/paste is risky; no firmware header struct is present here, so location/ownership is defined elsewhere.

Study notes: compare this file to `smu71_discrete.h` to see the family’s refactoring path. This older header is useful for spotting which concepts were stable from the start: DPM levels, soft registers, MC timing tables, and fuse-driven power policy.
