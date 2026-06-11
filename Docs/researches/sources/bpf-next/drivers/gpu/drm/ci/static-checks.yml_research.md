# Research: sources/bpf-next/drivers/gpu/drm/ci/static-checks.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/static-checks.yml`
- Purpose: GitLab CI definition for the `check-patch` static-check job.
- Important symbols/config: runs only for merge-request pipelines, extends x86_64 build container, and passes a curated `CHECKPATCH_TYPES` list to `check-patch.py`.
- Dependencies/integration/risk/study notes: depends on the Python helper and CI env vars; integration role is commit-policy/style gate; risk is narrow rule coverage and tightly curated type list that may miss other classes.
