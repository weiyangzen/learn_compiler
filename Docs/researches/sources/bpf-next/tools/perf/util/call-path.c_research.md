# Research: sources/bpf-next/tools/perf/util/call-path.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/call-path.c`
- Purpose: allocator and RB-tree insertion logic for context-sensitive call-path nodes.
- Important symbols/config: `call_path__init()`, `call_path_root__new/free()`, block allocator `call_path__new()`, tree insertion/find `call_path__findnew()`.
- Dependencies/integration: uses `call-path.h`, `rbtree`, and a block-list arena (`CALL_PATH_BLOCK_SIZE` chunks).
- Risks: ordering compares raw `sym` pointers then `ip`, which is fine for identity but not semantic ordering; root path is created without a parent and with null symbol/IP.
- Study notes: memory management is optimized for many small nodes by allocating fixed-size blocks and never freeing individual paths.
