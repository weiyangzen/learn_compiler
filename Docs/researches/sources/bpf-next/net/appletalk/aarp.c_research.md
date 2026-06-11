# Research: sources/bpf-next/net/appletalk/aarp.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/appletalk/aarp.c`
Purpose: AppleTalk Address Resolution Protocol implementation for Ethernet ELAP, plus proxy AARP support and proc-visible table iteration support.

Important symbols/configuration:
- Global tunables: `sysctl_aarp_expiry_time`, `sysctl_aarp_tick_time`, `sysctl_aarp_retransmit_limit`, `sysctl_aarp_resolve_time`.
- `struct aarp_entry` models resolved, unresolved, and proxy entries, with skb queueing for unresolved packets.
- Three hash tables: `resolved`, `unresolved`, `proxies`.
- Timer-driven maintenance via `aarp_timer`, `__aarp_kick`, `__aarp_expire_timer`, `aarp_expire_timeout`.
- Core protocol routines: `aarp_send_probe`, `__aarp_send_query`, `aarp_send_reply`, `aarp_rcv`, `aarp_send_ddp`.
- Exported helpers used by DDP: `aarp_send_ddp`, `aarp_proxy_remove`.

Dependencies/integration:
- Depends on AppleTalk structures/functions from `linux/atalk.h`, device address lookup via `atalk_find_dev_addr`, and SNAP registration via `register_snap_client`.
- Works with DDP transmit/receive paths and device notifier handling.
- Optional proc iteration API (`aarp_seq_ops`) is consumed by `atalk_proc.c`.

Risks:
- Single global `aarp_lock` protects all tables; simple but coarse.
- `unresolved_count` is incremented on new unresolved entries and decremented on resolution, but expiration helpers shown here do not visibly decrement it; worth checking broader semantics because timer scheduling depends on it.
- Address probing and proxy probing sleep (`msleep`) outside the lock, then re-enter; correctness depends on status flags surviving races.
- Comments note missing generic neighbour-discovery reuse and incomplete support for other media.

Study notes:
- Study `aarp_send_ddp` together with `ddp.c` send path; unresolved entries queue outgoing DDP frames until resolution.
- This file combines protocol logic, caching, retry policy, and operator observability.
