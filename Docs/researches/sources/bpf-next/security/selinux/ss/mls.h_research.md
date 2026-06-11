# Research: sources/bpf-next/security/selinux/ss/mls.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/mls.h`
Purpose: declares MLS operations and the MLS-range hash helper.

Important symbols/configuration: exposes validation, parse/format, conversion, transition, user-range setup, and NetLabel helpers; `mls_range_hash()` combines sensitivities and both category bitmaps with jhash.

Dependencies/integration: depends on `context.h`, `ebitmap.h`, and `policydb.h`; imported anywhere SELinux needs to manipulate the MLS dimension of a context.

Risks/study notes: config-off stubs for NetLabel return `-ENOMEM`, so callers must not confuse “feature disabled” with allocation failure unless they intentionally normalize both cases.
