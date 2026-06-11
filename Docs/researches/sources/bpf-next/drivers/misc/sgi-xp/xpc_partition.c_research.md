# Research: sources/bpf-next/drivers/misc/sgi-xp/xpc_partition.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xpc_partition.c`
- Purpose: partition discovery and lifecycle support, including reserved-page setup/discovery, remote reserved-page reads, activation/deactivation state transitions, disengage timeout handling, and nasid-mask queries.
- Important symbols/config: globals `xpc_exiting`, `xpc_rsvd_page`, `xpc_mach_nasids`, `xpc_partitions`; aligned alloc helper `xpc_kmalloc_cacheline_aligned()`, reserved-page access `xpc_get_rsvd_page_pa()`, `xpc_setup_rsvd_page()`, `xpc_get_remote_rp()`, `xpc_discovery()`, `xpc_deactivate_partition()`, `xpc_partition_disengaged()`, `xpc_initiate_partid_to_nasids()`.
- Dependencies: depends on XP hooks `xp_remote_memcpy`, `xp_pa`, `xp_socket_pa`, `xp_cpu_to_nasid`, plus `xpc_arch_ops` for activation/deactivation requests and partition-engagement tracking.
- Integration role: supplies the partition-level control plane that feeds `xpc_main.c` activation and `xpc_channel.c` channel setup.
- Risks: reserved-page probing is remote-memory dependent and retries via SAL-like callbacks; discovery logic assumes machine/partition nasid masks are trustworthy; disengage timeout can forcefully assume remote disengagement after deadline.
- Study notes: `ts_jiffies` in the reserved page is the “initialized/alive” marker; discovery walks regions/nasids rather than a direct partition table, which reflects the underlying hardware model.
