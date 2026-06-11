# Research: sources/bpf-next/tools/perf/tests/shell/drm_pmu.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/drm_pmu.sh`
- Purpose: tests that DRM PMU events are listable and usable via `perf stat`.
- Important symbols/config: opens every `/dev/dri/*` character device with major 226 to populate `/proc/$$/fdinfo`, then iterates `perf list --raw-dump drm-` events and checks each appears in `perf stat` output.
- Dependencies/integration: depends on DRM devices and perf’s DRM PMU integration.
- Risks/study notes: shell uses `eval` to allocate FDs dynamically; no DRM devices is treated as skip.
