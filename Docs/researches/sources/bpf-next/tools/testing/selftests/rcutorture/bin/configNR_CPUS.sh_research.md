# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/configNR_CPUS.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/configNR_CPUS.sh`
- Purpose: derives an expected CPU count from a config fragment.
- Important symbols: returns `1` for `CONFIG_SMP=n`, otherwise extracts `CONFIG_NR_CPUS=...`, else falls back to `cpus2use.sh`.
- Dependencies/integration: used by the KVM orchestration scripts to size guest vCPU allocation.
- Risks/study notes: only understands these two Kconfig signals; all other topology decisions are delegated.
