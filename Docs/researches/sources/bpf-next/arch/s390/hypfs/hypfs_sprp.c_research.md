# Research: sources/bpf-next/arch/s390/hypfs/hypfs_sprp.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_sprp.c`
- Purpose: debugfs/ioctl interface for DIAG 304 Set Partition-Resource Parameter operations.
- Important symbols: `hypfs_sprp_diag304()` wraps the diagnose and updates diag stats; `hypfs_sprp_create()` snapshots one-page PRP query data; `hypfs_sprp_ioctl()` only allows `HYPFS_DIAG304` for `CAP_SYS_ADMIN`; `__hypfs_sprp_ioctl()` copies command/data from userspace, validates command/subcode, optionally copies a page payload in/out, and returns firmware RC in `struct hypfs_diag304`.
- Dependencies/integration: gated by `sclp.has_sprp`, exposed as debugfs file `diag_304`, depends on physical-addressable page buffer.
- Risks/study notes: ioctl ABI is page-sized and user-pointer based; validation is minimal beyond command range and upper bits in `args[0]`, so exact struct layout from `<asm/hypfs.h>` matters.
