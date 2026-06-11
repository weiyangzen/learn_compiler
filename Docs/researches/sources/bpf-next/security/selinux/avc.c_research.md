# Research: sources/bpf-next/security/selinux/avc.c

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/selinux/avc.c`
- Purpose: SELinux Access Vector Cache implementation, including lookup, insert/update, reclaim, extended permissions, and audit integration.
- Important symbols: cache structures `avc_entry`, `avc_node`, `avc_cache`, `selinux_avc`; sizing macros `AVC_CACHE_SLOTS`, `AVC_DEF_CACHE_THRESHOLD`, `AVC_CACHE_RECLAIM`; fast paths `avc_lookup()`, `avc_has_perm_noaudit()`, `avc_has_perm()`, `avc_has_extended_perms()`; slow paths `avc_compute_av()`, `avc_insert()`, `avc_update_node()`, `slow_avc_audit()`.
- Dependencies/integration: depends on SELinux security-server helpers like `security_compute_av()`, `security_compute_xperms_decision()`, `security_sid_to_context()`, class metadata from `classmap.h`, tracepoints from `trace/events/avc.h`, and generic audit infrastructure.
- Risks/study notes: read-side lookup is RCU-based while updates use per-bucket spinlocks and RCU replacement/free. Extended permissions are layered on top of normal AV decisions and only materialized when needed. Reclaim is opportunistic and non-LRU despite the hint name. For study, trace the miss path: `avc_has_perm*()` -> `avc_compute_av()` -> `avc_insert()` -> later `avc_denied()` / audit.
