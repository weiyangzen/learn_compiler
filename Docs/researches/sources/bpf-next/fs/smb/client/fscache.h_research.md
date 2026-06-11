# Research: sources/bpf-next/fs/smb/client/fscache.h

Source group: `group-003661-5d321b492582`
Grouped report: `Docs/researches/groups/group-003661-5d321b492582_research.md`

## `sources/bpf-next/fs/smb/client/fscache.h`
Purpose: CIFS FS-Cache interface header. It defines volume/inode coherency payload formats and provides the exported API plus config-dependent inline stubs.

Important symbols and configuration:
- `struct cifs_fscache_volume_coherency_data` and `struct cifs_fscache_inode_coherency_data`: packed metadata sent to fscache to distinguish cache contents by share identity and inode change state.
- Under `CONFIG_CIFS_FSCACHE`, exported APIs declare super-cookie/inode-cookie lifecycle functions and inline helpers:
- `cifs_fscache_fill_coherency()`: derives cache coherency from inode `ctime` and `mtime`.
- `cifs_inode_cookie()`: obtains the netfs cache cookie from `CIFS_I(inode)->netfs`.
- `cifs_invalidate_cache()`: invalidates cache contents with current coherency and inode size.
- `cifs_fscache_enabled()`: tests whether a cookie is active.
- Without `CONFIG_CIFS_FSCACHE`, all helpers collapse to no-ops or false/NULL, preserving compile-time call sites without feature support.

Dependencies:
- Builds on `<linux/fscache.h>`, netfs inode embedding, and CIFS inode state from `cifsglob.h`.

Integration role:
- This header is the small abstraction layer consumed by `file.c` and inode lifecycle code so the rest of the client can use caching conditionally without pervasive `#ifdef`s.
- Mount option `fsc` from `fs_context.c` eventually controls whether these hooks matter at runtime.

Risks:
- The header currently duplicates several function declarations in the enabled section; harmless to C compilation, but it is a maintenance smell and suggests the interface block has drifted.
- Coherency excludes some identity fields on purpose; correctness therefore depends on the separate inode key and volume cookie identity logic in `fscache.c`.

Study notes:
- The most important runtime helpers for following call sites are `cifs_invalidate_cache()`, `cifs_fscache_enabled()`, and `cifs_fscache_unuse_inode_cookie()`.
- The stubbed-out `#else` half is important when reasoning about behavior on kernels built without FS-Cache: call sites remain valid but caching effects disappear entirely.
