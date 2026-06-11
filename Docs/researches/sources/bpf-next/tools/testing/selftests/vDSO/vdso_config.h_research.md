# Research: sources/bpf-next/tools/testing/selftests/vDSO/vdso_config.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vDSO/vdso_config.h`
Purpose: central architecture-to-symbol/version mapping for vDSO tests. Important configuration: sets `VDSO_VERSION`, `VDSO_NAMES`, and optional `VDSO_32BIT` based on predefined architecture macros, then exposes `versions[]` and `names[][]` tables. Integration role: lets generic tests resolve the correct exported symbol names and symbol-version strings per architecture. Risks/study notes: missing arch coverage or stale version indices will cause many tests to skip or mis-resolve symbols.
