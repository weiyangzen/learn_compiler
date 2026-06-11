# Research: sources/bpf-next/tools/perf/util/bpf_skel/bperf_cgroup.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_cgroup.h`
- Purpose: tiny shared constants header for cgroup bperf.
- Important symbols/config: `BPERF_CGROUP__MAX_LEVELS` and `BPERF_CGROUP__MAX_EVENTS`.
- Dependencies/integration: included by both BPF and user-space code; comments explicitly note these constants affect verifier/code-size viability.
- Risks: increasing constants can make the BPF program unverifiable.
- Study notes: this header is effectively a sizing contract.
