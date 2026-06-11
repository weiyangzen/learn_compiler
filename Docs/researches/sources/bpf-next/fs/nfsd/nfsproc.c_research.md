# Research: sources/bpf-next/fs/nfsd/nfsproc.c

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/nfsproc.c`
- Purpose: implements the NFSv2 procedure table and per-procedure handlers, translating decoded RPC arguments into VFS-layer helpers and shaping NFSv2-specific semantics/status mapping.
- Important symbols: `nfsd_map_status()` downgrades richer internal/NFSv3+/v4 errors to v2-compatible ones; handlers include `nfsd_proc_getattr`, `setattr`, `lookup`, `read`, `write`, `create`, `remove`, `rename`, `link`, `symlink`, `mkdir`, `rmdir`, `readdir`, `statfs`; `nfsd_procedures2[]` registers decode/encode/release/cache policies.
- Integration role: handlers rely on shared helpers such as `fh_verify`, `fh_getattr`, `nfsd_lookup`, `nfsd_read`, `nfsd_write`, `nfsd_create`, `nfsd_unlink`, `nfsd_rename`, `nfsd_readdir`; this file mostly adapts protocol quirks rather than doing filesystem work directly.
- Protocol quirks: `SETATTR` includes legacy “touch”-style timestamp heuristics; `CREATE` overloads regular file/device/fifo semantics and reuses `ATTR_SIZE` as encoded device info; `READ`/`WRITE` set `RQ_DROPME` on `nfserr_jukebox`; `READDIR` encodes cookies after entry emission.
- Caching/ABI relevance: `svc_procedure` entries specify cacheability (`RC_NOCACHE`, `RC_REPLBUFF`, `RC_REPLSTAT`) and `pc_xdrressize` estimates, which feed the duplicate reply cache and RPC layer sizing behavior.
- Risks: NFSv2 semantics are intentionally lossy versus newer protocols, so status remapping and create/setattr edge cases are easy regression points. Several handlers require careful `fh_put()` ownership discipline across success/error paths.
- Study notes: this is the clearest example of the old-version dispatch style. Compare its procedure table with `nfsxdr.c` to see end-to-end v2 request flow.
