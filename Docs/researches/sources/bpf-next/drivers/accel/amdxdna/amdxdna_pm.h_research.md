# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_pm.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pm.h`
- Purpose: PM API header plus helper for dropping `dev_lock` around runtime resume.
- Key symbols/config: `amdxdna_pm_resume_get_locked()` unlocks `dev_lock`, resumes, then relocks.
- Dependencies/integration: used by query/set/DPM code to avoid lock inversion with PM core.
- Risks/study notes: callers must tolerate state changes while `dev_lock` is temporarily dropped.
