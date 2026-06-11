# Research: sources/bpf-next/include/linux/bpf-cgroup-defs.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf-cgroup-defs.h`
- Purpose: shared type definitions for cgroup-BPF attachment state, kept separate from the heavier operational header.
- Important symbols:
  - `CGROUP_LSM_NUM` is `10` only when `CONFIG_BPF_LSM` is enabled.
  - `enum cgroup_bpf_attach_type` enumerates all cgroup attach hooks, including a reserved LSM range `[CGROUP_LSM_START, CGROUP_LSM_END]`.
  - `struct cgroup_bpf` stores effective program arrays, attached program lists/flags/revisions, storage list, inactive temp array, refcount, and deferred release work.
- Configuration/state:
  - Entire structure is replaced by empty `struct cgroup_bpf {}` when `CONFIG_CGROUP_BPF` is off.
  - `effective[]`, `progs[]`, `flags[]`, `revisions[]` are indexed by `MAX_CGROUP_BPF_ATTACH_TYPE`.
- Dependencies: RCU program arrays, hlist/list APIs, percpu refcounts, and workqueues.
- Integration role: embeds into cgroup state and backs attach/query/detach/update flows handled elsewhere.
- Risks:
  - Many arrays are indexed by attach type; enum ordering stability matters.
  - `inactive` is explicitly temporary state for attach/detach and needs careful lifetime handling.
- Study notes: pair this with `bpf-cgroup.h` for execution macros and attach APIs.
