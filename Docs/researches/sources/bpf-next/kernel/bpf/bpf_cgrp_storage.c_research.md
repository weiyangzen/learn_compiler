# Research: sources/bpf-next/kernel/bpf/bpf_cgrp_storage.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/bpf_cgrp_storage.c`
- Purpose: cgroup-backed local storage map implementation plus helper prototypes for BPF programs.
- Important symbols: `DEFINE_BPF_STORAGE_CACHE(cgroup_cache)`, `cgroup_storage_ptr()`, `bpf_cgrp_storage_lookup_elem()/update_elem()/delete_elem()`, helpers `bpf_cgrp_storage_get` and `bpf_cgrp_storage_delete`.
- Dependencies: generic local-storage core in `bpf_local_storage.*`, cgroup fd lookup/ref management, RCU-safe access to `cgroup->bpf_cgrp_storage`, BTF ID for `struct cgroup`.
- Integration role: adapts generic owner-attached local storage to cgroup lifetime and fd-based syscall access; helper prototypes expose typed access to BPF programs.
- Risks: helper creation path refuses dying cgroups; lookup/update paths depend on correct RCU context and cache/locking flags; no key iteration support.
- Study notes: compare with inode storage to see the shared local-storage pattern and the owner-specific acquisition rules.
