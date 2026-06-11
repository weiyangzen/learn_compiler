# Research: sources/bpf-next/tools/perf/dlfilters/dlfilter-test-api-v2.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/dlfilters/dlfilter-test-api-v2.c`
Purpose: same style of compatibility test as v0, but for the v2 dlfilter ABI.

Important symbols/configuration:
- Adds `PERF_DLFILTER_HAS_MACHINE_PID`.
- `struct perf_dlfilter_sample` includes `machine_pid` and `vcpu`.
- `struct perf_dlfilter_al` adds `priv`.
- `struct perf_dlfilter_fns` adds `al_cleanup`.
- Validation flow mirrors v0; `check_address_al()` conditionally invokes `al_cleanup`.

Dependencies:
- Same testing style: copied ABI types plus kernel UAPI headers.

Integration role:
- Ensures perf supports the newer ABI while remaining explicit about optional v2-only callback presence.

Risks:
- Same harness-value assumptions as v0.
- Optional `al_cleanup` means behavior differs by loader implementation; test already guards this.

Study notes:
- The delta from v0 to v2 is fully visible here and in `include/perf/perf_dlfilter.h`.
