# Research: sources/bpf-next/fs/verity/measure.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/measure.c`
Purpose: implements digest retrieval for verity files, both as an ioctl and as an LSM-only BPF kfunc.

- Important symbols: `fsverity_ioctl_measure()` copies out `struct fsverity_digest`; `fsverity_get_digest()` exports the raw digest plus algorithm IDs to in-kernel callers; `bpf_get_fsverity_digest()` exposes the same information through a dynptr-based kfunc; `fsverity_init_bpf()` registers the kfunc set.
- Dependencies: cached `fsverity_info`, BPF dynptr/BTF APIs, and public digest structs from `linux/fsverity.h`.
- Integration role: read-only consumer path for already-cached verity metadata. It lets userspace and BPF/LSM consumers inspect what digest the kernel is enforcing.
- Risks: callers must honor the returned algorithm ID; raw bytes alone are ambiguous. The BPF path carefully checks dynptr size, writability, and alignment; attachment is intentionally restricted to LSM programs to avoid recursion.
- Study notes: the kfunc is a notable ABI extension point; it makes fs-verity measurements available to BPF policy without reopening metadata parsing.
