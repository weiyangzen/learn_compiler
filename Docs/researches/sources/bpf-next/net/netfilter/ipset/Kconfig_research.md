# Research: sources/bpf-next/net/netfilter/ipset/Kconfig

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/Kconfig`
- Purpose: Kconfig menu for `ipset` core and concrete set implementations.
- Important configuration:
  - `IP_SET` enables the subsystem and selects `NETFILTER_NETLINK`.
  - `IP_SET_MAX` sets the default maximum number of sets, overridable by module parameter `max_sets`.
  - Bitmap families: `IP_SET_BITMAP_IP`, `IP_SET_BITMAP_IPMAC`, `IP_SET_BITMAP_PORT`.
  - Hash families: `IP_SET_HASH_IP`, `IP_SET_HASH_IPMARK`, `IP_SET_HASH_IPPORT*`, `IP_SET_HASH_NET*`, `IP_SET_HASH_MAC`, etc.
  - Collection type: `IP_SET_LIST_SET`.
- Dependencies/integration: these symbols are consumed by `ipset/Makefile`; user space is explicitly expected to use `ipset(8)`, while Netfilter consumers use the `"set"` match and `"SET"` target.
- Risks/constraints:
  - Some types are IPv4-only by description (`bitmap:*` IP variants); others are dual-stack.
  - `IP_SET_MAX` affects kernel memory footprint and namespace initialization behavior.
- Study notes: this file defines the supported set-type surface area; the concrete on-wire protocol and lifecycle live in `ip_set_core.c`.
