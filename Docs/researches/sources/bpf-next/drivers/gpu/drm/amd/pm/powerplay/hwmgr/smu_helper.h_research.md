# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.h

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.h`
- Purpose: declaration/macro header for the shared helper layer.
- Important symbols/config: defines the packed watermark table structs, exposes helper prototypes, and provides the register-field macro family (`PHM_SET_FIELD`, `PHM_GET_FIELD`, `PHM_READ_*`, `PHM_WRITE_*`, `PHM_WAIT_*`) built around token-pasted register names and mask/shift macros.
- Dependencies/integration: foundational include for hwmgr code that needs field-level register IO or common voltage/DPM helpers; `phm_get_sysfs_buf()` is a small sysfs formatting utility.
- Risks/study notes: macro-heavy API hides side effects and requires register naming conventions to match exactly; the forward declaration `struct pp_wm_sets_with_clock_ranges_soc15;` does not match the actual function prototype type `struct dm_pp_wm_sets_with_clock_ranges_soc15`; `phm_cf_want_microcode_fan_ctrl()` is declared here but not implemented in the visible subset.
