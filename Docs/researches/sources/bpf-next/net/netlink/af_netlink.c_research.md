# Research: sources/bpf-next/net/netlink/af_netlink.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/netlink/af_netlink.c`
Core PF_NETLINK implementation: socket lifecycle, portid lookup, bind/connect/send/recv, multicast delivery, kernel socket registration, dump/ack machinery, procfs iteration, and optional BPF iterator exposure. It is the main ABI surface for userspace netlink semantics.

Key symbols/configuration: global `nl_table` indexed by protocol, `nl_table_lock` plus `nl_table_users` for table mutation exclusion, `struct listeners` RCU mask cache, `netlink_{create,release,bind,connect,sendmsg,recvmsg}`, `netlink_{unicast,broadcast,ack,rcv_skb}`, `__netlink_kernel_create()`, `__netlink_dump_start()`, and `__nlmsg_put()`. Important visible policy/ABI knobs include `NETLINK_*` sockopts, `NETLINK_SKB_DST`, extack TLVs, `/proc/net/netlink`, and `CONFIG_PROC_FS` / `CONFIG_BPF_SYSCALL` branches.

Dependencies/integration: uses `af_netlink.h` data structures, `genetlink.h` synchronization counters, `rhashtable`, RCU, notifier chains, per-net ops, SCM creds, LSM hook `security_netlink_send()`, and rtnetlink early init. Generic netlink and sock_diag sit directly on top of this file’s exported helpers.

Risks/study notes: concurrency is the hard part here, especially `bound`/`portid` lockless reads paired with barriers, RCU socket lookup/removal, and dump teardown ordering around `genl_sk_destructing_cnt`. Also study the split between hashed sockets and `mc_list`, vmalloc-backed skb destruction, and how extack/policy metadata gets attached to `NLMSG_ERROR` and `NLMSG_DONE`.
