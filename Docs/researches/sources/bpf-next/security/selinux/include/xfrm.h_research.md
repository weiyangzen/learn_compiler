# Research: sources/bpf-next/security/selinux/include/xfrm.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/include/xfrm.h`
Purpose: declares SELinux hooks for XFRM/IPsec policy and state labeling, lookup, flow matching, and packet/session SID extraction.

Important symbols/configuration: `CONFIG_SECURITY_NETWORK_XFRM` controls whether the real implementation is active; `selinux_xfrm_refcount` drives `selinux_xfrm_enabled()`; `selinux_xfrm_notify_policyload()` bumps route generation IDs across all net namespaces after policy reload.

Dependencies/integration: depends on networking/XFRM headers and audit data types; these hooks sit between SELinux socket/packet checks and the kernel XFRM stack.

Risks/study notes: the `#else` side returns success/no-op and sets `SECSID_NULL`, so callers must treat “feature compiled out” differently from “packet unlabeled”; policy reload has network-wide routing cache implications.
