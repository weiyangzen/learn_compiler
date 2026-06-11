# Research: sources/bpf-next/net/psample/psample.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psample/psample.c`
Purpose: generic-netlink infrastructure for sampled packets and sample groups, including group lifetime management and packet+metadata export.

Important symbols/configuration:
- `psample_nl_family` defines the generic netlink family and two multicast groups: config and sample.
- `psample_group_get()`, `psample_group_take()`, `psample_group_put()` manage `struct psample_group` lifetime in a global list protected by `psample_groups_lock`.
- `psample_group_notify()` emits add/delete group notifications.
- `psample_sample_packet()` is the main export API: it builds a netlink message containing sample metadata, packet bytes (possibly truncated), and optional tunnel metadata.
- Under `CONFIG_INET`, tunnel info is serialized by `psample_ip_tun_to_nlattr()` and size-accounted by `psample_tunnel_meta_len()`.

Dependencies:
- Uses generic netlink, `struct psample_metadata`, `ip_tunnel_info`, and multicast listeners; exported APIs are intended for other kernel producers.

Integration role:
- Acts as a reusable userspace export bus for packet samples from elsewhere in the networking stack.

Risks:
- Message sizing is careful but fragile: metadata + packet data must stay under `PSAMPLE_MAX_PACKET_SIZE`.
- `group->seq` and `refcount` are protected only by the global spinlock; callers must respect that API.
- Uses `ktime_get_real()` timestamps, not monotonic time.

Study notes:
- Follow `psample_sample_packet()` end-to-end; it is the effective ABI definition for consumers.
