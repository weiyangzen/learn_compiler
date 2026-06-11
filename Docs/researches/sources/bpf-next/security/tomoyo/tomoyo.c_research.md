# Research: sources/bpf-next/security/tomoyo/tomoyo.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/tomoyo/tomoyo.c`
Registers TOMOYO as an LSM and wires kernel hook callbacks to TOMOYO permission functions. Important symbols are `tomoyo_domain`, task-domain lifecycle handlers (`tomoyo_task_alloc/free`, `tomoyo_cred_prepare`, exec transition helpers), the `tomoyo_hooks` array, `tomoyo_blob_sizes`, `DEFINE_SRCU(tomoyo_ss)`, and `DEFINE_LSM(tomoyo)`. Dependencies are the LSM framework, `common.h`, and many TOMOYO permission helpers; integration role is the central hook-registration and per-task security blob ownership point. Risks/study notes: exec transition state uses `old_domain_info` refcounts carefully, many path hooks construct transient `struct path` views, and `initcall_fs = tomoyo_interface_init` couples LSM registration with the securityfs interface.
