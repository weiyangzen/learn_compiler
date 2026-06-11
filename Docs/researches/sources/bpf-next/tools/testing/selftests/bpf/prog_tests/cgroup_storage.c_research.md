# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_storage.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_storage.c`
Purpose: tests per-cgroup storage behavior in both normal packet-counting use and an out-of-bounds regression scenario.

Important symbols/configuration: `test_cgroup_storage()` joins a cgroup and netns, attaches `bpf_prog`, then uses repeated `ping` to verify every second packet is dropped and inspects the single storage entry through `bpf_map__get_next_key`, `lookup_elem`, and `update_elem`. `test_cgroup_storage_oob()` attaches `trigger_oob` and creates a socket to hit a `cgroup/sock_create` path that previously could OOB-read.

Dependencies/integration: uses `cgroup_storage.skel.h`, cgroup/network helpers, and actual packet traffic.

Risks: the normal test assumes only one storage key exists and that ping behavior is stable in the isolated namespace. The OOB test is mostly a crash/regression sentinel; success is “nothing bad happened.”

Study notes: the first test demonstrates live mutation of cgroup local storage from user space to perturb subsequent BPF behavior.
