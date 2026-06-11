# Research: sources/bpf-next/net/can/proc.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/can/proc.c`
- Purpose: exposes PF_CAN core runtime state via `/proc/net/can`, including packet statistics and receive-list dumps for global/device-specific filter tables.
- Important symbols and deps: proc entry names like `stats`, `reset_stats`, `rcvlist_*`; `can_stat_update()` updates rolling rates and ratios once per second, while `can_rcvlist_*_proc_show()` traverse RCU-protected receiver lists. Depends on `struct net->can`, `receiver`, CAN core receive-list stats, procfs `seq_file`, and netdevice iteration.
- Integration, risks, study notes: `user_reset` is a file-global flag, so reset requests are not obviously per-netns from this file alone; stats logic guards against jiffies and counter overflow by reinitializing. Useful entry points for understanding CAN core fanout are `can_print_rcvlist()` and `can_init_proc()/can_remove_proc()`.
