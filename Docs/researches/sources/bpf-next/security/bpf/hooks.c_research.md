# Research: sources/bpf-next/security/bpf/hooks.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/bpf/hooks.c`
Purpose: registers the BPF LSM as a real LSM provider and installs hook dispatch entries.

Important symbols/configuration:
- `bpf_lsm_hooks[]` is auto-expanded from `linux/lsm_hook_defs.h`, mapping each hook to `bpf_lsm_<hook>`.
- Adds explicit `inode_free_security -> bpf_inode_storage_free`.
- `bpf_lsmid`, `bpf_lsm_init()`, `bpf_lsm_blob_sizes`, and `DEFINE_LSM(bpf)` wire it into LSM init.
- Blob sizing reserves inode storage for `struct bpf_storage_blob`.

Dependencies:
- Depends on generic LSM registration and BPF LSM hook shims from `<linux/bpf_lsm.h>`.

Integration role:
- This is the registration layer that makes eBPF-implemented LSM programs active and allocates needed inode-side storage.

Risks:
- Hook coverage is generated from the master hook list, so signature drift between hook defs and `bpf_lsm_*` wrappers would break build/runtime.

Study notes:
- The only hand-added hook is inode security blob cleanup; everything else is macro-generated.
