# Research: sources/bpf-next/security/selinux/include/avc.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/avc.h`
- Purpose: primary interface to the Access Vector Cache, including permission checks, audit helpers, callbacks, and stats.
- Important symbols: `avc_has_perm()`, `avc_has_perm_noaudit()`, `avc_has_extended_perms()`, `avc_audit_required()`, `avc_audit()`, `AVC_CALLBACK_*`, `AVC_EXT_IOCTL`, `AVC_EXT_NLMSG`, `avc_policy_seqno()`.
- Dependencies: SELinux class/permission definitions (`flask.h`, `av_permissions.h`, `security.h`) and kernel audit types.
- Integration role: almost every decision point in `hooks.c` funnels through this API; `avc_policy_seqno()` also drives revalidation and task/file caches.
- Risks: audit behavior is subtle, especially `auditdeny` semantics in `avc_audit_required()`; callers using `*_noaudit` must explicitly audit if needed.
- Study notes: understand `struct av_decision` flow and how permissive/neveraudit flags affect both return codes and logging.
