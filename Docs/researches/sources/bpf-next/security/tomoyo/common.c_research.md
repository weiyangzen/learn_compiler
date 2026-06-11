# Research: sources/bpf-next/security/tomoyo/common.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/common.c`
- Purpose: central control-plane for TOMOYO securityfs interfaces, policy/profile serialization, manager authorization, namespace-aware reads/writes, supervisor query handling, stats, and built-in policy loading.
- Important symbols/config: string tables (`tomoyo_mode`, `tomoyo_mac_keywords`, `tomoyo_condition_keyword`, `tomoyo_path_keyword`, `tomoyo_socket_keyword`), namespace globals (`tomoyo_namespace_list`, `tomoyo_namespace_enabled`), manager toggle (`tomoyo_manage_by_non_root`), query queues/waitqueues, stat counters, and interface dispatch in `tomoyo_open_control()`.
- Core flows: `tomoyo_read_control()` / `tomoyo_write_control()` wrap all `/sys/kernel/security/tomoyo/*` file IO; `tomoyo_parse_policy()` handles `delete` and namespace prefixes; `tomoyo_write_domain()`, `tomoyo_write_exception()`, `tomoyo_write_profile()`, `tomoyo_write_manager()`, `tomoyo_write_stat()` dispatch updates; corresponding read functions emit policy text incrementally via `tomoyo_io_buffer`.
- Dependencies: relies heavily on types/prototypes from `common.h`; update helpers from `domain.c`, parsing helpers elsewhere (`tomoyo_write_file`, `tomoyo_write_group`, `tomoyo_write_misc`, network writers), memory/name helpers, audit/logging, and kernel primitives (`SRCU`, `mutex`, `copy_to_user`, wait queues, RCU task lookup).
- Integration role: this is the user/kernel boundary for TOMOYO policy management and the runtime supervisor path (`tomoyo_supervisor()`); it also converts in-kernel state back into canonical policy text, so userland tools and built-in policy parsing both depend on its formats staying stable.
- Risks: many state machines in `head->r.*`/`head->w.*` are subtle; partial flush semantics and queue pointers require referenced strings to stay alive; policy parsing mutates input buffers in place; query list removal in `tomoyo_write_answer()` races intentionally with readers and relies on list discipline; `tomoyo_manager()` gates all writes and mixes UID checks with manager-entry matching.
- Study notes: trace `tomoyo_write_control()` first, then `tomoyo_parse_policy()`, then per-interface handlers; for read paths, follow `tomoyo_flush()` and the `r.step` state machines; `tomoyo_supervisor()` is the main enforcing/learning-mode fork and links audit, auto-learning, and userspace approval.
