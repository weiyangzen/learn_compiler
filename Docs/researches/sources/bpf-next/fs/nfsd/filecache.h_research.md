# Research: sources/bpf-next/fs/nfsd/filecache.h

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/filecache.h`
- Purpose: declares the filecache data structures, bit flags, and exported APIs used across nfsd.
- Important symbols: `struct nfsd_file_mark` wraps a shared inode `fsnotify_mark`; `struct nfsd_file` holds hashed open-state, refcount, permissions mask, GC/LRU links, and direct-I/O alignment data. Flag bits `NFSD_FILE_HASHED`, `PENDING`, `REFERENCED`, `GC`, `RECENT` define the state machine.
- Dependencies/configuration: requires fsnotify backend types; exposed APIs align with RPC use (`nfsd_file_acquire*`) and localio (`nfsd_file_put_local`, `nfsd_file_file`).
- Integration role: shared interface between RPC procedures, VFS helpers, local I/O support, and per-net disposal processing in `netns.h`.
- Risks/study notes: comments matter here; they explain why `nfsd_file_mark` keeps a second refcount apart from fsnotify’s own, and why `nf_inode` cannot be treated as a referenced inode pointer.
