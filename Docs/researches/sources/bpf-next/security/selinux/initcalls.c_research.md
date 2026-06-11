# Research: sources/bpf-next/security/selinux/initcalls.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/initcalls.c`
Purpose: aggregates SELinux subsystem initcalls into one device-initcall entrypoint.

Important symbols/configuration: `selinux_initcall()` runs `init_sel_fs()`, network port/node/interface/netlink init, then optional InfiniBand and netfilter init under config guards; it preserves the first nonzero error while continuing later initializers.

Dependencies/integration: depends on prototypes from `initcalls.h`; used from the SELinux LSM definition to bring up selinuxfs and policy-derived caches.

Risks/study notes: initialization is intentionally best-effort across subsystems, so later pieces may come up even if an earlier component failed; study the called init functions for actual resource ownership and failure impact.
