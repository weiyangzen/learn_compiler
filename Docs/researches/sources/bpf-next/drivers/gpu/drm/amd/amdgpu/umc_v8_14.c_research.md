# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_14.c

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_14.c`
Purpose: lightweight UMC v8.14 RAS backend focused on CE/UE counter reads and initialization.

Important symbols/configuration: `get_umc_v8_14_reg_offset()` uses channel stride plus `UMC_V8_14_INST_DIST`. Error counts are read from `regUMCCH0_GeccErrCnt`, with CE and uncorrectable counts coming from separate fields in the same register. `umc_v8_14_ras_hw_ops` only exposes `.query_ras_error_count`.

Dependencies/integration: depends on `amdgpu_ras`, `amdgpu_umc`, and generated `umc_8_14_0_*` headers. Uses the generic channel iterator.

Integration role: a simpler per-version RAS implementation where counter registers already separate correctable and uncorrectable totals, so there is no address-retirement or MCA decode path in this file.

Risks: no error-address query path is defined here, so integration must rely on other mechanisms or accept count-only reporting. The code assumes the Gecc counter fields use the same init baseline for both CE and UE deltas.

Study notes: this is one of the cleanest UMC backends in the set; compare it with v12.0 to see how much complexity comes from deferred error handling and address retirement.
