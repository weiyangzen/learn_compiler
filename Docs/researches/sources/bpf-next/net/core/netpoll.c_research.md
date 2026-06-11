# Research: sources/bpf-next/net/core/netpoll.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/netpoll.c`
- Purpose: low-level polling/transmit framework for netconsole, crash dump, and debugger traffic over a net device without normal stack assumptions.
- Important symbols: `netpoll_poll_dev()` drives `ndo_poll_controller` plus NAPI polling under `npinfo->dev_lock`; `__netpoll_send_skb()` performs locked transmit with retry/poll fallback and deferred queueing; `netpoll_send_udp()` builds raw Ethernet/IP/UDP frames; `__netpoll_setup()` / `netpoll_setup()` attach `struct netpoll_info` to a device; cleanup is split across `__netpoll_cleanup()`, `do_netpoll_cleanup()`, and `netpoll_cleanup()`.
- Dependencies/config: depends on device `ndo_netpoll_setup/cleanup`, NAPI ownership fields, workqueues, RCU, IPv4/IPv6 helpers, and carrier/IP auto-discovery.
- Integration role: provides an out-of-band network path usable when normal scheduling/memory conditions are bad.
- Risks: many paths assume IRQ-state and lock ordering discipline; transmit retry logic can defer indefinitely via workqueue if device stays busy; cleanup uses RCU/delayed-work subtleties to avoid use-after-free.
- Study notes: the local-IP overwrite guard `netpoll_local_ip_unset()` is a notable correctness point for IPv6-union handling.
