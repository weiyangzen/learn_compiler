# Research: sources/bpf-next/include/uapi/linux/nilfs2_api.h

Source group: `group-003877-5d620d859ffb`
Grouped report: `Docs/researches/groups/group-003877-5d620d859ffb_research.md`

## `sources/bpf-next/include/uapi/linux/nilfs2_api.h`
Purpose: userspace NILFS2 API header for ioctls and user-visible metadata structures used to inspect and manage checkpoints, segment usage, block mappings, and filesystem maintenance operations.

Important symbols/configuration:
- Core structs:
  - `nilfs_cpinfo`, `nilfs_cpstat` for checkpoint metadata/statistics.
  - `nilfs_suinfo`, `nilfs_suinfo_update`, `nilfs_sustat` for segment usage and updates.
  - `nilfs_cpmode` for checkpoint/snapshot mode changes.
  - `nilfs_argv` is a generic userspace vector descriptor carrying base pointer, member count/size, flags, and start index.
  - `nilfs_period`, `nilfs_vinfo`, `nilfs_vdesc`, `nilfs_bdesc` model checkpoint ranges and virtual/disk block mappings.
- Inline flag helpers:
  - `NILFS_CPINFO_FNS`, `NILFS_SUINFO_FNS`, `NILFS_SUINFO_UPDATE_FNS` generate flag test/set/clear helpers.
  - `nilfs_suinfo_clean()` checks `sui_flags == 0`.
- Mode constants: `NILFS_CHECKPOINT`, `NILFS_SNAPSHOT`.
- Ioctl namespace: `NILFS_IOCTL_IDENT` = `'n'`.
- Ioctls include checkpoint mode change/deletion, get cp/su/vinfo/bdesc data, cleaner operations, sync, resize, allocation range update, and segment usage update.

Dependencies:
- Includes `<linux/types.h>` and `<linux/ioctl.h>`.
- Depends on fixed-width UAPI integer types and ioctl encoding macros `_IOW`, `_IOR`, `_IOWR`.

Integration role:
- Primary control plane between userspace utilities and the NILFS2 kernel filesystem.
- `nilfs_argv` suggests bulk or indexed retrieval/update patterns where the kernel interprets user memory buffers described by the struct.
- ABI matters for filesystem tools, cleaners, snapshot managers, and resize/maintenance utilities.

Risks:
- `nilfs_argv.v_base` is a raw userspace pointer encoded as `__u64`; 32/64-bit compatibility and alignment handling are critical in consumers.
- Bitflag helpers use `1UL << enum`, so callers must preserve enum/value consistency and avoid width assumptions if extended.
- The header does not document `v_flags` semantics, so callers need implementation/docs elsewhere.
- `NILFS_IOCTL_CLEAN_SEGMENTS` uses `struct nilfs_argv[5]`, which is nontrivial ABI and easy to misuse without matching kernel expectations.

Study notes:
- Separate “query metadata” structs from “descriptor” structs: `cpinfo/suinfo` describe state, `vdesc/bdesc` describe block provenance.
- Ioctls using `_IOWR` likely mutate the passed `nilfs_argv` bookkeeping as part of iterative enumeration.
