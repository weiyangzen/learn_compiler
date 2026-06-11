# Research: sources/bpf-next/drivers/gpu/drm/ci/container.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/container.yml`
- Purpose: CI variables file defining extra Debian packages for build/test container flavors and disabling unused container jobs.
- Important symbols/config: sets `CI_REPOSITORY_URL`/`CI_COMMIT_SHA` override for drm-ci reuse; per-image `EXTRA_LOCAL_PACKAGES` extend package sets for build/test images; many inherited jobs are disabled with `when: never`.
- Dependencies/integration/risk/study notes: integrates with imported freedesktop CI templates; role is container composition rather than runtime logic; risk is drift between package lists and actual job needs, especially duplicated cross-arch dependency sets.
