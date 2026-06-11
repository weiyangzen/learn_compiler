# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_pm.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pm.c`
- Purpose: generic runtime/system PM bridge for AMD XDNA devices.
- Key symbols/config: autosuspend delay `5000 ms`, `amdxdna_pm_suspend()/resume()`, `amdxdna_pm_resume_get()`, `amdxdna_pm_suspend_put()`, `amdxdna_pm_init()/fini()`.
- Dependencies/integration: delegates actual device suspend/resume to `dev_info->ops`; higher-level query/set/submit paths call `resume_get` wrappers around operations needing hardware access.
- Risks/study notes: `amdxdna_pm_resume_get()` forcibly sets suspended state on resume failure; PM init immediately arms autosuspend after marking device active, so missing reference counting elsewhere can cause unexpected suspend timing.
