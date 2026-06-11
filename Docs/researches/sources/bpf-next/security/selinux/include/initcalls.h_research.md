# Research: sources/bpf-next/security/selinux/include/initcalls.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/initcalls.h`
- Purpose: prototypes for SELinux subsystem init routines.
- Important symbols: `init_sel_fs()`, `sel_netport_init()`, `sel_netnode_init()`, `sel_netif_init()`, `sel_netlink_init()`, `sel_ib_pkey_init()`, `selinux_nf_ip_init()`, `selinux_initcall()`.
- Dependencies: none beyond normal C declarations.
- Integration role: centralizes init entry points for SELinux submodules and late registration pieces like netfilter.
- Risks: ordering matters but is not described here; actual sequencing must be studied in callers.
- Study notes: use this as the map of SELinux sub-initializers present in this subset.
