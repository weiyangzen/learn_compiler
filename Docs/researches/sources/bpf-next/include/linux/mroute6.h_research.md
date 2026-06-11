# Research: sources/bpf-next/include/linux/mroute6.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mroute6.h`
- IPv6 multicast-routing companion to `mroute.h`, with IPv6 socket/ioctl hooks, route lookup, and `mfc6_cache`.
- Important symbols: `ip6_mroute_setsockopt()`, `ip6_mr_input()`, `ip6_mr_output()`, `ip6mr_get_route()`, `mroute6_is_socket()`, `ip6mr_sk_ioctl()`, `struct mfc6_cache`.
- Integration role: IPv6 multicast stack uses common `mr_mfc` state from `mroute_base.h` while adding IPv6 address keys and socket-specific helpers.
- Risks/study notes: ioctl helper explicitly stages typed userspace buffers for two commands before calling the generic handler. As with IPv4, config stubs silently redirect/disable behavior, e.g. fallback to `ip6_output()` when multicast routing is off.
