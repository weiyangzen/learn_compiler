# Research: sources/bpf-next/net/core/sock.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/sock.c`
- Purpose: central socket-core implementation for generic `struct sock` lifecycle, buffering, locking, socket options, protocol registration, and memory accounting.
- Important symbols: capability helpers `sk_ns_capable`/`sk_capable`/`sk_net_capable`; queue/receive path `__sock_queue_rcv_skb`, `__sk_receive_skb`; timeout helpers `sock_get_timeout`, `sock_copy_user_timeval`, `sock_set_timeout`; socket options `sk_setsockopt`/`sk_getsockopt`; lifecycle `sk_alloc`, `sk_clone`, `sk_free`, `sk_destruct`, `sock_init_data_uid`; memory helpers `__sk_mem_schedule`, `__sk_mem_reclaim`, `sock_kmalloc`; protocol registry `proto_register`/`proto_unregister`.
- Configuration/state: global tunables `sysctl_wmem_max`, `sysctl_rmem_max`, `sysctl_wmem_default`, `sysctl_rmem_default`; static keys `memalloc_socks_key`, `net_high_order_alloc_disable_key`; per-AF lock-class keys and names for lockdep; optional blocks under `CONFIG_PAGE_POOL`, `CONFIG_PROC_FS`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_CGROUP_BPF`, `CONFIG_MEMCG`.
- Dependencies: heavily callback-driven through `struct proto` and `struct proto_ops`; integrates with memcg/proto-memory, cgroup BPF sock ops/storage, reuseport, sock_diag, XFRM, filters/BPF attach APIs, net namespaces, procfs, busy-poll, and device binding.
- Integration role: this is the shared substrate that AF/protocol implementations rely on for common semantics; protocols plug in via `sk->sk_prot` and family ops, while higher-level sysctls and diagnostics observe the state maintained here.
- Risks: extremely concurrency-sensitive code around `sk_refcnt`, `sk_wmem_alloc`, RCU frees, backlog handling, lock ordering (`sk_lock`, callback locks, queue locks), and raw `sock_copy()` field-copy boundaries; option handling mixes capability checks, compat time layouts, and protocol-specific callbacks, so regressions can break ABI or privilege boundaries.
- Study notes: follow the lifecycle in order: `sk_alloc` -> `sock_init_data_uid` -> option/config changes -> RX/TX accounting (`sock_wfree`/`sock_rfree`) -> `sk_common_release`/`sk_free`; also track which paths require socket lock versus BH lock versus RCU.
