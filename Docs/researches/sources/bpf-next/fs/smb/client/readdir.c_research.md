# Research: sources/bpf-next/fs/smb/client/readdir.c

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/readdir.c`
- Purpose: directory enumeration implementation, including search-session management, parsing of multiple SMB directory info levels, dcache priming, and optional cached-dirent replay.
- Important symbols/config: `cifs_readdir()`, `initiate_cifs_search()`, `find_cifs_entry()`, `cifs_filldir()`, `cifs_prime_dcache()`, `cifs_fill_common_info()`, `cifs_posix_to_fattr()`, and the `cifs_dirent` helpers for each info level. `UNICODE_NAME_MAX` bounds UTF-16 to UTF-8 expansion scratch space.
- Dependencies: `server->ops->query_dir_first/query_dir_next`, cached-dir support (`open_cached_dir`, `cached_fid`), metadata conversion helpers from `inode.c`/`link.c`/reparse code, and VFS `dir_emit*`.
- Integration role: feeds lookup and metadata caches during enumeration. It can synthesize `cifs_fattr` from directory entries, pre-populate dentries/inodes, and populate the per-directory cache for later replay.
- Risks/study notes: correctness depends on resume-key bookkeeping, handling of `.`/`..`, variable-length entry parsing, and the distinction between server inode numbers and generated `iunique()` values. The most useful flow to trace is `cifs_readdir()` -> `find_cifs_entry()` -> `cifs_filldir()` -> `cifs_prime_dcache()`.
