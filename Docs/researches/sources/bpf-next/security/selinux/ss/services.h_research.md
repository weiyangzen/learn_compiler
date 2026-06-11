# Research: sources/bpf-next/security/selinux/ss/services.h

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/services.h`
Purpose: shared declarations for SELinux security-service state and context-conversion helpers.

Important symbols/configuration: `struct selinux_mapping` and `struct selinux_map` define kernel-class to policy-class mapping; `struct selinux_policy` packages `sidtab`, `policydb`, and `latest_granting`; `struct convert_context_args` feeds policy-reload SID conversion.

Dependencies: depends on `policydb.h`; referenced by `services.c` and `sidtab.c`.

Integration role: small but central ABI between the runtime policy engine and SID table conversion logic.

Risks: `selinux_map.perms` is fixed to 32 permission bits, matching the classic AV bitmap width; extended permissions are handled elsewhere. `selinux_policy` is `__randomize_layout`, so only typed field access is safe.

Study notes: this header clarifies that policy reload conversion is a cross-file collaboration: `sidtab.c` owns traversal, `services.c` owns semantic context remapping.
