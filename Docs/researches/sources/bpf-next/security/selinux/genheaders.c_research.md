# Research: sources/bpf-next/security/selinux/genheaders.c

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/selinux/genheaders.c`
- Purpose: host-side code generator that emits SELinux compile-time headers `flask.h` and `av_permissions.h`.
- Important symbols: `struct security_class_mapping`, included data tables `classmap.h` and `initial_sid_to_string.h`, helper `stoupperx()`, `main()` generation logic.
- Dependencies/integration: invoked from the SELinux Makefile as `genheaders`; output headers define security class IDs, initial SID IDs, a socket-class helper, and per-class permission bitmasks consumed by SELinux kernel code.
- Risks/study notes: generator hard-fails if a class declares more than 32 permissions because access vectors are emitted as `1U << j`. Output is entirely data-driven from the included tables, so changing policy-class metadata affects kernel ABI-facing constants at build time.
