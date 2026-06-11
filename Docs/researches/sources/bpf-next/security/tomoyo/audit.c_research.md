# Research: sources/bpf-next/security/tomoyo/audit.c

Source group: `group-004203-9cd942961e08`
Grouped report: `Docs/researches/groups/group-004203-9cd942961e08_research.md`

## `sources/bpf-next/security/tomoyo/audit.c`

TOMOYO audit logging implementation: formatting, queueing, quota checks, and userspace read/poll support for `/sys/kernel/security/tomoyo/audit`.

Purpose and integration role:
- Builds structured audit records from `tomoyo_request_info`, including task credentials, object metadata, execve argv/envp snapshots, and domain name.
- Queues logs in an in-kernel linked list and exposes consumer-facing `read`/`poll` helpers.

Important symbols/configuration:
- `tomoyo_print_bprm()`: serializes `argv[]` and `envp[]` from `linux_binprm`, escaping bytes and truncating safely.
- `tomoyo_print_header()`: formats timestamp, profile/mode/grant status, task IDs/UIDs/GIDs, and optional path metadata.
- `tomoyo_init_log()`: assembles full multi-line log with optional exec or symlink context.
- Audit queue state: `struct tomoyo_log`, `tomoyo_log`, `tomoyo_log_lock`, `tomoyo_log_count`, `tomoyo_log_wait`.
- Policy decision: `tomoyo_get_audit()` selects grant/reject logging based on loaded profile config, category fallback, ACL condition overrides, and queue length.
- Emission/consumption: `tomoyo_write_log2()`, `tomoyo_write_log()`, `tomoyo_read_log()`, `tomoyo_poll_log()`.

Dependencies:
- Strong reliance on `common.h` for TOMOYO core types, profile/config lookups, memory quota accounting, path/domain helpers, and keyword tables.
- Uses current task credential helpers, `ktime_get_real_seconds()`, `poll_wait()`, and slab allocators.
- Queue pressure is bounded both by profile preference `TOMOYO_PREF_MAX_AUDIT_LOG` and global memory quotas `tomoyo_memory_quota[TOMOYO_MEMORY_AUDIT]`.

Risks:
- Logging can be suppressed by policy-not-loaded state, queue length caps, or memory quota exhaustion; absence of logs is not equivalent to absence of events.
- `tomoyo_print_bprm()` and `tomoyo_init_log()` can allocate substantial buffers on exec-heavy paths.
- Audit entry size accounting intentionally rounds allocations; quota behavior depends on allocator size classes, not just string length.
- Reader side pops entries destructively; this is a single-consumer queue model, not a replayable log.

Study notes:
- For behavior, read `tomoyo_get_audit()` first, then `tomoyo_write_log2()`.
- For exec auditing details, inspect how `tomoyo_print_bprm()` walks argument pages and how `tomoyo_init_log()` appends `exec={...}`.
- The exported audit file semantics are driven by `tomoyo_read_log()` plus `tomoyo_poll_log()`, not by seq_file.
