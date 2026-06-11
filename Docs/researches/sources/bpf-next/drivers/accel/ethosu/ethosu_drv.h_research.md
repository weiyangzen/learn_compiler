# Research: sources/bpf-next/drivers/accel/ethosu/ethosu_drv.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/ethosu_drv.h`
- Purpose: small private per-file structure for Ethos-U.
- Key symbols/config: `ethosu_file_priv` with `edev` and `drm_sched_entity`.
- Dependencies/integration: populated in `ethosu_open()` and used by job submission.
- Risks/study notes: no extra locking/state beyond scheduler entity, so per-file behavior is intentionally thin.
