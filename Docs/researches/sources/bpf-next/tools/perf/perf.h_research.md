# Research: sources/bpf-next/tools/perf/perf.h

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/perf.h`
Purpose: small shared perf-wide constants/types header.

Important symbols/configuration:
- `MAX_NR_CPUS` fixed at `4096`.
- `enum perf_affinity` defines affinity scopes: system, node, CPU.

Dependencies:
- None visible.

Integration role:
- Common lightweight definitions included across the perf codebase.

Risks:
- Fixed CPU ceiling may matter for array sizing or validations in consumers.

Study notes:
- Minimal here; most broader perf state/config lives in other headers.
