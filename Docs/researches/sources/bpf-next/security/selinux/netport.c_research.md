# Research: sources/bpf-next/security/selinux/netport.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/netport.c`
Purpose: caches `(protocol, port)` to SID mappings for fast port label lookup.

Important symbols/configuration: `SEL_NETPORT_HASH_SIZE`/`SEL_NETPORT_HASH_BKT_LIMIT` shape a bounded hash cache; `sel_netport_sid_slow()` resolves through `security_port_sid()` and inserts a cached `netport_security_struct`; flush clears all buckets on policy changes.

Dependencies/integration: uses RCU plus a spinlock, relies on `objsec.h` structures and `security.h` port SID lookup, and is initialized from the SELinux initcall path.

Risks/study notes: like `netnode.c`, bounded buckets trade memory predictability for possible churn under collisions; failures in policy lookup warn and propagate, while memory allocation failures are intentionally non-fatal.
