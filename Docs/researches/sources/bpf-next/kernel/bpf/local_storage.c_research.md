# Research: sources/bpf-next/kernel/bpf/local_storage.c

Source group: `group-003903-8ea123d44cad`
Grouped report: `Docs/researches/groups/group-003903-8ea123d44cad_research.md`

## `sources/bpf-next/kernel/bpf/local_storage.c`

Purpose: implements cgroup local storage maps, including shared and per-CPU variants, plus allocation/linking of storage objects to cgroups.

Important symbols/configuration:
- `struct bpf_cgroup_storage_map` wraps `struct bpf_map` with `spinlock_t lock`, an RB tree, and a linked list.
- Key shape depends on `attach_type_isolated()`: either full `struct bpf_cgroup_storage_key` or bare `u64 cgroup_inode_id`.
- Core map ops: `cgroup_storage_lookup_elem()`, `cgroup_storage_update_elem()`, `cgroup_storage_get_next_key()`, `cgroup_storage_seq_show_elem()`, and `cgroup_storage_map_ops`.
- Per-CPU helpers are split out as `bpf_percpu_cgroup_storage_copy()` and `bpf_percpu_cgroup_storage_update()`.
- Lifecycle helpers: `bpf_cgroup_storage_alloc()`, `bpf_cgroup_storage_link()`, `bpf_cgroup_storage_unlink()`, `bpf_cgroup_storage_free()`.

Dependencies:
- Compiled only under `CONFIG_CGROUP_BPF`.
- Depends on cgroup internals (`../cgroup/cgroup-internal.h`), BPF local storage abstractions, map value helpers (`copy_map_value`, `check_and_init_map_value`, spin-lock aware copying), RCU, RB trees, and per-CPU allocation.
- BTF validation via `cgroup_storage_check_btf()` ensures key types match the expected storage-key ABI.

Integration role:
- Acts as the backing map type for cgroup-attached BPF state.
- Associates a program’s auxiliary storage slots via `bpf_cgroup_storage_assign()`.
- Exposes storage contents to both BPF runtime lookups and bpffs seq dumping.

Risks:
- Storage objects are indexed in both RB tree and linked lists; link/unlink must update both structures under lock.
- Shared storage updates use buffer replacement plus RCU free; per-CPU updates rely on rounded allocation sizes and careful copy rules to avoid data leaks.
- `map_delete_elem` is intentionally unsupported; lifetime is governed by cgroup/program linkage, not arbitrary key deletion.
- Key comparison behavior changes with map key size, so callers must match the intended isolated/non-isolated mode exactly.

Study notes:
- Separate the map-object layer from per-cgroup storage-object lifecycle; they are related but distinct.
- Shared vs per-CPU paths diverge in allocation, copy/update semantics, and seq display, but share the same indexing/linkage machinery.
- `cgroup_storage_seq_show_elem()` is useful for understanding the externally visible layout differences between shared and per-CPU storage.
