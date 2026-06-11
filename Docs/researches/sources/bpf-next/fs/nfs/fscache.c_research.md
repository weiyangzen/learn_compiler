# Research: sources/bpf-next/fs/nfs/fscache.c

Source group: `group-003610-e19837409175`
Grouped report: `Docs/researches/groups/group-003610-e19837409175_research.md`

## `sources/bpf-next/fs/nfs/fscache.c`
- Purpose: NFS integration with FS-Cache/netfs for superblock cache keys, per-inode cookies, cache enable/disable on open, and read-path bridging from netfs subrequests into NFS pageio.
- Important symbols:
  `nfs_fscache_get_super_cookie` builds a volume key from NFS client address/version plus server/fs/mount parameters and acquires an FS-Cache volume.
  `nfs_fscache_init_inode` acquires per-file cookies keyed by NFS filehandle and auxiliary coherency data.
  `nfs_fscache_open_file` / `nfs_fscache_release_file` toggle cache usage and invalidate on writable opens.
  `nfs_netfs_issue_read` converts a `netfs_io_subrequest` into NFS folio reads via `nfs_pageio_init_read` and `nfs_read_add_folio`.
  `nfs_netfs_read_completion` aggregates completion/error accounting back into the netfs layer.
- Dependencies/configuration:
  compiled against `linux/fscache.h` and `linux/netfs.h`; behavior assumes NFS inode state from `internal.h` and open contexts from the core client.
  cache key construction includes address family, port, mount flags, rsize/wsize, attr cache timeouts, and auth flavor.
- Integration role: lets generic netfs/fscache infrastructure use NFS as the origin fetcher while preserving NFS coherency rules and open-context credentials.
- Risks:
  cache uniqueness is sensitive to key construction; mismatches here would alias incompatible mounts.
  `nfs_netfs_issue_read` walks the page cache xarray directly and may partially submit before an add-folio error.
  writable opens invalidate cache content aggressively, which is correct but important for performance analysis.
- Study notes: pair this with `fscache.h`; the refcounting and completion contract for `nfs_netfs_io_data` is split across the two files.
