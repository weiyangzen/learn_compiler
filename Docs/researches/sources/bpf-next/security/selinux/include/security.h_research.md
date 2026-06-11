# Research: sources/bpf-next/security/selinux/include/security.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/include/security.h`
Purpose: central SELinux security-server interface header, defining SIDs/classes constants, policy version limits, mount-label flags, runtime `selinux_state`, access-decision structs, and the main policy/context lookup APIs.

Important symbols/configuration: `POLICYDB_VERSION_*` pins supported binary policy formats; `selinux_state` holds initialization, policycap bits, status page, and the current policy under RCU; `enforcing_enabled()` and `selinux_initialized()` use acquire/release or `READ_ONCE` for race-safe state reads; many `selinux_policycap_*()` helpers gate feature behavior; `SECURITY_FS_USE_*` describes per-filesystem labeling modes.

Dependencies/integration: pulls in kernel concurrency/types headers plus SELinux `flask.h` and `policycap.h`; nearly every SELinux source file depends on these declarations for SID translation, access-vector computation, policy load/commit/cancel, NetLabel interop, and status updates.

Risks/study notes: this is an ABI-like contract inside SELinux, so version/max constants and capability indices must stay aligned with policy compiler/userspace; many helpers hide configuration changes behind inline stubs, which can make features appear present but inert; note the explicit deprecation behavior of `checkreqprot_get()`.
