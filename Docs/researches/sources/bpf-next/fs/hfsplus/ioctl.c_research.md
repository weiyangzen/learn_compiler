# Research: sources/bpf-next/fs/hfsplus/ioctl.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/ioctl.c`
- Small ioctl layer exposing HFS+-specific boot “blessing” support.
- Important symbols: `HFSPLUS_IOC_BLESS`, `hfsplus_ioctl_bless()`, `hfsplus_ioctl()`. The bless path updates `finder_info[0]`, `[1]`, and `[5]` in both primary and backup volume headers.
- Dependencies/integration: uses VFS dentry/inode state, `dentry->d_fsdata` as the blessed CNID source, and `sbi->vh_mutex` to serialize volume-header mutation.
- Risks/study notes: write is privilege-gated with `CAP_SYS_ADMIN` but does not persist by itself here; correctness depends on later superblock commit. The hard-link comment is important: it deliberately uses `d_fsdata` instead of inode number for firmware-visible boot target identity.
