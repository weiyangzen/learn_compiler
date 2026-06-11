# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/flush_utils.h

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/flush_utils.h`
Purpose: small interface header for the cache-flush test helpers. Important configuration: `CACHELINE_SIZE=128` and `PERF_L1D_READ_MISS_CONFIG` encodes the perf hardware-cache event used by all three mitigation tests. Integration role: keeps the PMU config and function prototypes shared and consistent. Risks/study notes: the fixed 128-byte cacheline assumption is architecture-specific and directly affects expected miss calculations.
