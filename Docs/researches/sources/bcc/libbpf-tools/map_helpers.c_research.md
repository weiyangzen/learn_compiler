# Research: sources/bcc/libbpf-tools/map_helpers.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/map_helpers.c`
- **Purpose:** Implements `dump_hash()` for userspace libbpf tools to bulk-read hash map keys/values, optionally deleting entries as they are consumed.
- **Important symbols/configuration:** `batch_map_ops` is a process-global capability cache; `dump_hash_batch()` uses `bpf_map_lookup_batch()` / `bpf_map_lookup_and_delete_batch()`, while `dump_hash_iter()` falls back to `bpf_map_get_next_key()` plus per-key lookup/delete. Input validation rejects null buffers and zero key/value sizes.
- **Dependencies/integration/risks:** Depends on `<bpf/bpf.h>` APIs via the header. It is a shared helper for tools that want map draining without embedding kernel-version checks. Risk areas are pointer arithmetic on `void *` (GNU C extension), the global `batch_map_ops` affecting all future calls after one `EINVAL`, and reliance on caller-provided `invalid_key` for iterative traversal correctness.
