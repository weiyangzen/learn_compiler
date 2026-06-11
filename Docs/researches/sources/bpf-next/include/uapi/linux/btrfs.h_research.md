# Research: sources/bpf-next/include/uapi/linux/btrfs.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/btrfs.h`
Primary Btrfs ioctl UAPI header: it defines ioctl numbers, feature bits, flags, and a large set of argument/result structs for subvolumes, devices, scrub, balance, qgroups, send/receive, encoded I/O, and search. Key symbols include `BTRFS_IOCTL_MAGIC`, the many `BTRFS_IOC_*` opcodes, feature masks (`BTRFS_FEATURE_*`), subvolume/device selection flags, and large ABI structs like `btrfs_ioctl_vol_args_v2`, `btrfs_ioctl_balance_args`, `btrfs_ioctl_search_args_v2`, and `btrfs_ioctl_encoded_io_args`. Dependencies are `linux/types.h`, `linux/ioctl.h`, and `linux/fs.h`; integration role is broad userspace administration, introspection, backup, dedupe, and raw-format-aware operations. Risks are high because many structs contain unions, flexible arrays, `__user` pointers, version-extended reserved areas, and semantic flag masks that vary by ioctl; study should focus on which fields are in/out, padding-to-fixed-size conventions, and forward-compatibility rules around reserved bytes.
