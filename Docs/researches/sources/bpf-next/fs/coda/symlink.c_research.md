# Research: sources/bpf-next/fs/coda/symlink.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/coda/symlink.c`
Purpose: provides symlink page-cache fill logic for Coda symlinks. Important symbol: `coda_symlink_filler()` wired into `coda_symlink_aops.read_folio`, which fetches the symlink target via `venus_readlink()`. It depends on `folio` APIs, `ITOC(inode)` to get the Coda fid, and the Venus RPC layer. Integration role: lazy symlink target population through the address-space layer; study note is that the read length starts at `PAGE_SIZE`, so target truncation/termination behavior is entirely delegated to `venus_readlink()`.
