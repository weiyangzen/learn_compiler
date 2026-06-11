# Research: sources/bpf-next/drivers/gpu/drm/ci/gitlab-ci.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/gitlab-ci.yml`
- Purpose: top-level DRM CI pipeline composition file combining imported Mesa/freedesktop templates with local build/test/static-check/KUnit jobs and global variables/rules.
- Important symbols/config: defines artifact URLs, S3/JWT handling, upstream kernel branch, pinned Mesa/drm-ci revisions, default `before_script` that downloads Mesa CI payload, and reusable rule blocks (`.build-rules`, `.container-rules`, etc.); includes many external/local YAML files and enumerates pipeline stages.
- Dependencies/integration/risk/study notes: heavily depends on external GitLab projects and raw URL includes; integration role is the orchestration root for the whole CI subset; risks are high coupling to external commit SHAs, many indirect rule sources not visible here, and complex scheduling semantics split across local/imported files.
