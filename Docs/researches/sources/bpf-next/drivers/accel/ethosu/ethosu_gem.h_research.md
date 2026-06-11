# Research: sources/bpf-next/drivers/accel/ethosu/ethosu_gem.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/ethosu_gem.h`
- Purpose: Ethos-U GEM object declarations and validated-cmdstream metadata.
- Key symbols/config: `ethosu_validated_cmdstream_info`, `ethosu_gem_object`, `to_ethosu_bo()`, and BO creation prototypes.
- Dependencies/integration: used by GEM and job code.
- Risks/study notes: `info != NULL` is used as a marker that a BO is a cmdstream BO, not a data BO.
