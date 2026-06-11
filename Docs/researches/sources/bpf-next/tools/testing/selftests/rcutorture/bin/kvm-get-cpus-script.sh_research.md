# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-get-cpus-script.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-get-cpus-script.sh`
- Purpose: generates an awk helper that hands out the next N CPUs in topology-informed order and can persist allocator state.
- Important symbols: generated functions `gotcpus()`, `nextcpus(n)`, and `dumpcpustate()`, seeded from `kvm-assign-cpus.sh` output and optional state file.
- Dependencies/integration: used by batch/run scripts to spread QEMU affinity assignments.
- Risks/study notes: state persistence only makes sense if the underlying machine topology has not changed.
