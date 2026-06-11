# Research: sources/bpf-next/drivers/accel/ethosu/Makefile

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/Makefile`
- Purpose: build composition for the Ethos-U driver.
- Key symbols/config: `ethosu-y += ethosu_drv.o ethosu_gem.o ethosu_job.o`.
- Dependencies/integration: tied to `CONFIG_DRM_ACCEL_ARM_ETHOSU`.
- Risks/study notes: only three source objects, so most behavior is concentrated in those files plus shared DRM helpers.
