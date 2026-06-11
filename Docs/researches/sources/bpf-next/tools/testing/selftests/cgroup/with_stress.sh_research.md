# Research: sources/bpf-next/tools/testing/selftests/cgroup/with_stress.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/with_stress.sh`
Purpose: wrapper to run an arbitrary command repeatedly while background stressors perturb cgroup state. Important symbols/config: stressors `stress_fork()` and `stress_subsys()`, `-s` to select stress functions, `-d` duration, `-c` controller name, and `init_and_check()` which toggles `cgroup.subtree_control` for capability probing. Dependencies: mounted cgroup2, writable `cgroup.subtree_control`, shell command passed after options. Integration role: amplifies race windows for selftests by concurrently toggling subtree controller state or spawning trivial processes. Risks: stress loops are infinite until explicit `SIGTERM`; command execution uses `$*` unquoted, so argument splitting follows shell rules; relies on `mount | head -1` behavior for cgroup2 discovery. Study notes: the script treats any nonzero command exit as terminal and propagates that status after killing stress workers.
