# Research: sources/bpf-next/drivers/accel/ethosu/ethosu_job.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/ethosu_job.h`
- Purpose: Ethos-U job structure and job-layer API.
- Key symbols/config: `ethosu_job` with cmd BO, region BO list, SRAM size, scheduler fences, and `kref`.
- Dependencies/integration: used by driver open/close and submit path.
- Risks/study notes: fixed `region_bo` arrays are sized by `NPU_BASEP_REGION_MAX`, matching hardware region registers.
