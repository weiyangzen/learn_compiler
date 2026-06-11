# Research: sources/bpf-next/include/linux/fanotify.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fanotify.h`
- Purpose: internal fanotify policy/mask definitions used by fsnotify/fanotify core beyond the raw UAPI.
- Important symbols: grouped masks such as `FANOTIFY_ADMIN_INIT_FLAGS`, `FANOTIFY_USER_INIT_FLAGS`, `FANOTIFY_MARK_FLAGS`, event classes like `FANOTIFY_PERM_EVENTS`, `FANOTIFY_EVENTS`, `FANOTIFY_OUTGOING_EVENTS`, and response validation mask `FANOTIFY_RESPONSE_VALID_MASK`.
- Dependencies/integration: builds on `<uapi/linux/fanotify.h>` and kernel `sysctl.h`; encodes privilege model, mark semantics, and internal-only group flags (`FANOTIFY_UNPRIV`).
- Risks/study notes: this header is central to userspace capability gating and event validity. The `#undef` block intentionally forbids old UAPI “ALL” constants internally to avoid version-skew mistakes.
