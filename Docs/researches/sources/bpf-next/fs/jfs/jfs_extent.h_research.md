# Research: sources/bpf-next/fs/jfs/jfs_extent.h

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_extent.h`
- Purpose: public interface for extent allocation helpers plus the `INOHINT()` macro used as a default physical placement hint.
- Important symbols: `INOHINT(ip)`, `extAlloc`, `extHint`, `extRecord`.
- Dependencies: relies on `JFS_IP(ip)->ixpxd` and `addressPXD/lengthPXD` from inode/extent headers.
- Integration role: small shim header consumed by file growth and mapping code.
- Risks: `INOHINT()` assumes the inode extent descriptor is valid and uses its tail block as a locality hint; callers must not treat that as a guarantee.
