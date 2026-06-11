# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_gmu.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_gmu.xml`
- Purpose: register database for GMU and related always-on/power-management/control blocks across A6xx-family chips, plus RSCC-side registers in the same domain.
- Important symbols/configuration: domain `A6XX` uses `prefix="variant"` and `varset="chip"`; inline bitsets define `A6XX_GMU_GPU_IDLE_STATUS`, `A6XX_GMU_OOB`, `A6XX_HFI_IRQ`, and `A6XX_HFI_H2F`; key registers cover firmware versioning, CM3 boot/reset, HFI interrupt queues, power-collapse controls, RPMH voting, always-on counters, and AO interrupt status.
- Dependencies: imports `adreno_common.xml`; uses XML `variants` heavily (`A6XX`, `A7XX`, `A8XX-`, `A6XX-A7XX`) to encode cross-generation address/layout divergence inside one file.
- Integration role: central source for low-level GMU/firmware handshake, power-state telemetry, and interrupt routing definitions that driver code or generated accessors need for bring-up, suspend/resume, and fault handling.
- Risks: same logical register names appear at different offsets for different variants, and some offsets are reused with different field layouts (`GMU_SPTPRAC_PWR_CLK_STATUS`); duplicated entries are present (`GPU_CS_SENSOR_GENERAL_STATUS`, `GPU_CS_AMP_CALIBRATION_DONE`), so consumers must respect variant filters and avoid assuming uniqueness by name or offset alone.
- Study notes: follow the variant annotations first, then the register name. The file spans more than GMU proper: later offsets describe RSCC sequencer/TCS status and GPU current-sensor support, so logical grouping is broader than the filename suggests.
