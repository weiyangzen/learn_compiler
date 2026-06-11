# Research: sources/bpf-next/drivers/misc/sgi-xp/xpc_main.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xpc_main.c`
- Purpose: top-level XPC module lifecycle, heartbeat checker, discovery startup, partition/channel infrastructure setup/teardown, kthread management, sysctl/module parameters, and shutdown/reboot handling.
- Important symbols/config: sysctl-backed timers `xpc_hb_interval`, `xpc_hb_check_interval`, `xpc_disengage_timelimit`; threads `xpc_hb_checker()` and `xpc_initiate_discovery()`; channel manager `xpc_channel_mgr()`, kthread helpers `xpc_activate_kthreads()`/`xpc_create_kthreads()`, partition setup `xpc_setup_partitions()`, exit path `xpc_do_exit()`, die/reboot notifiers.
- Dependencies: requires `xpc_arch_ops` to provide architecture-specific activation, heartbeat, chctl, and payload behavior; uses global XP interface setup via `xpc_set_interface()`.
- Integration role: orchestrator for the whole XPC subsystem, exporting the API once initialization succeeds and withdrawing it during teardown.
- Risks: shutdown path is complex and must serialize discovery thread, heartbeat thread, disengage timers, and remote deactivation; kthread creation failure can force channel disconnects; multiple timers/threads interact through shared state and waits.
- Study notes: this file contains policy, not transport details; the per-partition channel manager loop is the core runtime scheduler once a partition is active.
