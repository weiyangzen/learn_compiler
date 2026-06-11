# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-assign-cpus.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-assign-cpus.sh`
- Purpose: emits awk assignments describing NUMA/cache-derived CPU groupings.
- Important symbols: walks sysfs `node*/cpu*/cache/index*/shared_cpu_list`, chooses a “split index,” and prints `cpu[node][idx]`, `nodecpus[node]`, `numnodes`.
- Dependencies/integration: feeds `kvm-get-cpus-script.sh` for affinity distribution.
- Risks/study notes: best-effort only; on missing sysfs structure it emits awk comments rather than failing hard.
