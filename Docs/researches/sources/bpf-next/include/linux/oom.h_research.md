# Research: sources/bpf-next/include/linux/oom.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/oom.h`
- Public OOM-killer control and metadata header.
- Important symbols/config: `enum oom_constraint`, `struct oom_control`, origin/victim flag helpers, `check_stable_address_space()`, `oom_badness()`, `out_of_memory()`, notifier registration, and global enable/disable controls.
- Dependencies/integration: ties scheduler/task state, memcg, nodemasks, and MM fault handling into the OOM path.
- Risks/study notes: `check_stable_address_space()` is a subtle MM safety gate around OOM reaping and page faults; it returns `VM_FAULT_SIGBUS` when mappings are unstable. `struct oom_control` fields mix caller-supplied inputs and internal selection state, so only part of it is for setup.
