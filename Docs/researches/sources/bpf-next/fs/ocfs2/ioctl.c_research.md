# Research: sources/bpf-next/fs/ocfs2/ioctl.c

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/ioctl.c`
- Purpose: OCFS2 ioctl and file-attribute entrypoint, including fs geometry/info queries, allocator stats, reflink, trim, group growth, reserved-space ops, and move-extents.
- Important symbols/config: `ocfs2_fileattr_get/set()` translate VFS fileattr flags to `ip_attr`; `ocfs2_info_handle_*()` services the `OCFS2_IOC_INFO` multiplexed ABI using `ir_magic`, `ir_code`, and `ir_size`; `ocfs2_ioctl()` dispatches `OCFS2_IOC_*`, `FITRIM`, and `OCFS2_IOC_MOVE_EXT`; `CONFIG_COMPAT` adds 32-bit pointer handling in `ocfs2_compat_ioctl()`.
- Dependencies/integration: pulls live state from inode/super/journal, system inodes, global bitmap/group descriptors, and move-extents/reflink implementations; coherent vs non-coherent info scans either take cluster locks or read raw blocks directly.
- Risks/study notes: userspace ABI validation is per-request and size-sensitive; non-coherent free-space scans intentionally bypass some normal validation/locking and clamp bad `bg_bits`; request-array handling (`oi_requests`) is pointer-chasing code worth auditing for compat and partial-fill behavior.
