# Research: sources/bpf-next/fs/dlm/memory.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/memory.h`
- Purpose: public allocator/free declarations for DLM object types.
- Important symbols: wrappers for `dlm_rsb`, `dlm_lkb`, LVBs, `dlm_mhandle`, `writequeue_entry`, `dlm_msg`, `dlm_callback`.
- Dependencies: opaque types from the rest of DLM.
- Integration role: keeps callers away from raw cache names and allows implementation-specific freeing rules.
- Risks: none in-file; correctness depends on pairing alloc/free APIs with the right object lifetime domain.
- Study notes: presence of message/writequeue allocators shows that comms buffering is intentionally routed through the shared memory layer.
