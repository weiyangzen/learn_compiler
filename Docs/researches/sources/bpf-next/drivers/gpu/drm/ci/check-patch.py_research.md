# Research: sources/bpf-next/drivers/gpu/drm/ci/check-patch.py

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/check-patch.py`
- Purpose: MR-only helper to run `scripts/checkpatch.pl` across all commits since merge-base with the target branch.
- Important symbols/config: constructs `repourl` from `CI_MERGE_REQUEST_PROJECT_PATH`, fetches target branch into a temporary remote, computes `ancestor` via `git merge-base`, then runs `checkpatch.pl --git ancestor...` using `CHECKPATCH_TYPES`.
- Dependencies/integration/risk/study notes: depends on GitLab MR env vars and local `scripts/checkpatch.pl`; integration role is style/policy validation in static checks; risks are direct environment-variable assumptions, no structured parsing of `checkpatch` output, and the unused `errors` variable indicates dead code.
