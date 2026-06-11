# Research: sources/bpf-next/fs/afs/callback.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/callback.c`
Purpose: handles callback breaks from fileservers, including mmap invalidation and volume-level callback resets. Key symbols: `afs_invalidate_mmap_work()`, `afs_init_callback_state()`, `afs_break_callback()`, `afs_break_callbacks()`, `afs_break_volume_callback()`, `afs_lookup_volume_rcu()`.
Dependencies: vnode/server/volume state from `internal.h`, inode lookup under RCU, workqueues, seqlocks, and tracepoints. Integration role: coherence layer that reacts to server notifications and forces local cache revalidation.
Risks: correctness depends on subtle locking/RCU sequencing around volume trees and callback state; `afs_break_some_callbacks()` mutates the callback array in place while grouping by volume ID. Study notes: mmap invalidation is deferred to workqueue context via `unmap_mapping_pages()`.
