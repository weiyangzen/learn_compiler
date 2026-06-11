# Research: sources/bpf-next/drivers/gpu/drm/ci/lava-submit.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/lava-submit.sh`
- Purpose: prepares DUT environment and submits a LAVA job with overlays for firmware and freshly built kernel artifacts.
- Important symbols/config: sources `FDO_CI_BASH_HELPERS`, resolves rootfs via `fdo_find_s3_path`, writes filtered env vars to `dut-env-vars.sh`, builds `LAVA_EXTRA_OVERLAYS`, then invokes `lava-job-submitter` with many CI-provided parameters.
- Dependencies/integration/risk/study notes: depends on helper shell functions, S3 artifact layout, and `lava-job-submitter`; integration role is the bridge from build artifacts to farm execution; risks are strong dependence on env correctness and extensive indirect behavior hidden in external tooling.
