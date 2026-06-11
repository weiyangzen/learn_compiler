# Research: sources/bpf-next/drivers/gpu/drm/ci/test.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/test.yml`
- Purpose: defines hardware LAVA IGT jobs and software-driver test jobs for multiple GPU/display stacks.
- Important symbols/config: `.lava-test` extracts `install.tar` then runs `lava-submit.sh`; `.lava-igt:*` specialize arch and dependencies; large matrix of device jobs sets `DRIVER_NAME`, `DEVICE_TYPE`, `DTB`, boot method, firmware overlays, shard counts, and runner tags; `.software-driver` uses `crosvm-runner.sh` with `igt_runner.sh`.
- Dependencies/integration/risk/study notes: depends on imported farm/test templates, previously built kernel + IGT artifacts, and `install` payloads; integration role is execution matrix definition; risk is large duplication and many per-device constants that must stay aligned with artifact naming and farm capabilities.
