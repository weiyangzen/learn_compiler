# Research: sources/bpf-next/include/linux/bpf_lsm.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_lsm.h`
- Purpose: BPF-LSM integration header exposing generated hook entry points, verifier hooks, trust/sleepability checks, inode storage access, and some dentry/xattr helpers.
- Important symbols:
  - `LSM_HOOK` macro expansion declares `bpf_lsm_<hook>()` for every hook in `lsm_hook_defs.h`.
  - `struct bpf_storage_blob` embeds per-object local storage.
  - `bpf_lsm_blob_sizes` provides offsets into security blobs.
  - `bpf_lsm_verify_prog()`, `bpf_lsm_is_sleepable_hook()`, `bpf_lsm_is_trusted()` gate verifier/runtime behavior.
  - `bpf_inode()` computes the BPF storage blob location inside `inode->i_security`.
  - Inode storage proto declarations and freeing helpers are exposed.
- Configuration/state:
  - Entire feature set is gated by `CONFIG_BPF_LSM`; otherwise inline stubs return `false`, `NULL`, or `-EOPNOTSUPP`.
- Dependencies: scheduler, core BPF/verifier types, LSM hook definitions, inode/dentry/xattr structures.
- Integration role: bridges BPF programs into the LSM hook framework and exposes storage/helpers specific to security-object attachment.
- Risks:
  - `bpf_inode()` does pointer arithmetic on `inode->i_security`; correct blob sizing and layout are critical.
  - Trust/sleepability properties affect verifier and runtime semantics, so mismatches would be serious.
- Study notes: the hook declaration macro shows breadth of integration, but not policy details; implementations are elsewhere.
