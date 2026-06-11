# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_hierarchical_stats.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_hierarchical_stats.c`
Purpose: integration test for cgroup hierarchical stats accumulation using rstat, a flushing BPF program, and pinned cgroup_iter readers.

Important symbols/configuration: `setup_bpffs()`, `setup_cgroups()`, `setup_cgroup_iter()`, and `attach_processes()` create the environment. `check_attach_counters()` reads pinned iterator outputs from bpffs and validates leaf counts and ancestor aggregation relationships. The comments describe the three-program design: counter, flusher, dumper.

Dependencies/integration: requires bpffs mountability, cgroup hierarchy creation, forking child processes into leaf cgroups, and `cgroup_hierarchical_stats.skel.h`.

Risks: infrastructure-heavy and dependent on rstat/kernel support. Output parsing from pinned iterator files is strict.

Study notes: although the BPF programs are unseen, the harness makes the aggregation model explicit: leaf counters sum into parents and ultimately root.
