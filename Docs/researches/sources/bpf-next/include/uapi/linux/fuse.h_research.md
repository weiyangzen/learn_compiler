# Research: sources/bpf-next/include/uapi/linux/fuse.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fuse.h`
- Purpose: the main FUSE protocol header, defining protocol version 7.45, message opcodes, init flags, request/reply structs, notifications, ioctls, directory entry encoding, security-context extensions, io-uring support, and long changelog history.
- Important symbols: `FUSE_KERNEL_VERSION/MINOR_VERSION`, `enum fuse_opcode`, `enum fuse_notify_code`, core structs (`fuse_in_header`, `fuse_out_header`, `fuse_attr`, `fuse_init_in/out`, `fuse_open_*`, `fuse_read/write_*`, `fuse_statx_*`, `fuse_dirent*`, many notify structs), feature flags (`FUSE_*`, `FOPEN_*`, `FATTR_*`), and FUSE device ioctls.
- Dependencies/integration/risk: dual-use by kernel and userspace, with careful 64-bit padding and feature negotiation. This header is heavily ABI-sensitive; study the changelog and init-flag negotiation first, because many later structs/flags are only valid after negotiated capability support.
