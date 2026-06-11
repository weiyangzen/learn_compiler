# Research: sources/bpf-next/tools/include/uapi/linux/fscrypt.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/fscrypt.h`
Purpose: fscrypt userspace API for encryption policies, key specifiers, and key-management ioctls. Important symbols are policy/version constants, `struct fscrypt_policy_v1/v2`, `fscrypt_key_specifier`, add/remove/status structs, and the `FS_IOC_*_ENCRYPTION_*` ioctl set; dependencies are `linux/ioctl.h` and `linux/types.h`. Integration role: it standardizes both legacy descriptor-based and newer identifier-based key handling, with compatibility aliases for non-kernel userspace. Risks/study notes: v1 vs v2 policy semantics differ materially, some names are explicitly deprecated, and the flexible-array ioctl payloads require careful sizing and alignment.
