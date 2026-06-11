# Research: sources/bpf-next/drivers/gpu/drm/radeon/uvd_v2_2.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v2_2.c`
- Purpose: newer UVD resume/fence/semaphore support for RV7xx/Evergreen/Sumo/Cayman-era hardware.
- Important symbols/configuration: `uvd_v2_2_fence_emit()` writes both sequence and full fence address; `uvd_v2_2_semaphore_emit()` programs hardware semaphore low/high address registers; `uvd_v2_2_resume()` extends resume logic with firmware-visible `chip_id`.
- Dependencies/integration: falls back to `uvd_v1_0_resume()` for `CHIP_RV770`; otherwise depends on generic UVD resume and device-family enumeration from Radeon core.
- Risks: `chip_id` mapping is a hardcoded switch; unsupported families return `-EINVAL`. Address programming assumes exact firmware expectations for shifted low/high semaphore fields.
- Study notes: main value here is ABI/hardware protocol differences from v1.0, especially semaphore support and firmware chip identification.
