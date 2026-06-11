# Research: sources/bpf-next/tools/perf/util/bpf_skel/perf_version.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/perf_version.h`
- Purpose: embeds a build-time `PERF_VERSION` string into `.rodata` for metadata validation.
- Important symbols/config: `bpf_metadata_perf_version[]`.
- Dependencies/integration: included during BPF builds; comment references `tests/shell/record_bpf_metadata.sh`.
- Risks: depends on build system defining `PERF_VERSION`.
- Study notes: this is tooling metadata, not runtime logic.
