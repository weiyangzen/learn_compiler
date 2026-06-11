# Research: sources/bpf-next/kernel/bpf/inode.c

Source group: `group-003903-8ea123d44cad`
Grouped report: `Docs/researches/groups/group-003903-8ea123d44cad_research.md`

## `sources/bpf-next/kernel/bpf/inode.c`

Purpose: implements bpffs, the minimal pseudo-filesystem used to pin BPF programs, maps, and links, expose some pinned objects for reading/iteration, and parse mount-time delegation options.

Important symbols/configuration:
- `enum bpf_type`, `bpf_any_get()`, `bpf_any_put()`, and `bpf_fd_probe_obj()` abstract over pinned object kinds.
- `bpf_get_inode()`, `bpf_mkdir()`, `bpf_mkprog()`, `bpf_mkmap()`, `bpf_mklink()`, `bpf_mkobj_ops()` create bpffs inodes and attach BPF object pointers via `i_private`.
- `bpffs_map_fops` plus seq helpers (`map_seq_*`) implement debug-only `cat` support for maps whose map ops provide `map_seq_show_elem`.
- `bpf_obj_pin_user()` / `bpf_obj_get_user()` are the user-facing pin/get paths used by `bpf(2)`.
- Mount options are parsed by `bpf_parse_param()` into `struct bpf_mount_opts`, including `delegate_cmds/maps/progs/attachs`; symbolic names are resolved via vmlinux BTF enums.

Dependencies:
- VFS core (`fs_context`, dentries, inode ops, seq_file, security hooks).
- BPF core object APIs for prog/map/link refcounting and fd creation.
- Optional preload integration via `preload/bpf_preload.h` and `bpf_preload_ops`.

Integration role:
- Serves as the persistence layer for BPF object pinning and iterator pinning.
- Exposes mount-policy knobs used for BPF token delegation without hardcoding enum names; BTF lookup lets `/proc/mounts` and mount parsing stay aligned with current enum definitions.
- Auto-populates special iterator links through `populate_bpffs()` if preload support is available.

Risks:
- `inode->i_private` carries live object pointers, so correct ref acquisition/release in creation, destruction, and lookup paths is essential.
- Delegation parsing mixes symbolic and numeric masks; incorrect privilege checks would broaden mount-based delegation.
- Map seq output is explicitly unstable/debug-only; consumers should not treat it as a stable ABI.
- `bpf_lookup()` reserves dotted names for future extensions, so filesystem semantics intentionally differ from a normal directory.

Study notes:
- Follow object lifetime across `bpf_obj_do_pin()`, inode destruction (`bpf_destroy_inode()`), and `bpf_obj_do_get()`.
- The mount-option/BTF-enum helpers are a distinct subsystem inside this file; they are about administration policy, not object pinning.
- `populate_bpffs()` is serialized by `bpf_preload_lock` because it crosses into a helper module and user-mode interaction.
