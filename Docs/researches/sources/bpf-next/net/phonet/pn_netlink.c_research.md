# Research: sources/bpf-next/net/phonet/pn_netlink.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/pn_netlink.c`
Purpose: rtnetlink control plane for Phonet interface addresses and routes, plus notifications and dump handlers.

Important symbols/configuration:
- `phonet_address_notify()` / `rtm_phonet_notify()` emit multicast rtnetlink updates.
- `addr_doit()` handles `RTM_NEWADDR/DELADDR`; `getaddr_dumpit()` enumerates configured device addresses.
- `route_doit()` handles `RTM_NEWROUTE/DELROUTE`; `route_dumpit()` enumerates routes.
- `phonet_rtnl_msg_handlers[]` binds Phonet rtnetlink opcodes to handlers with unlocked RTNL flags.

Dependencies:
- Calls directly into `pn_dev.c` address/route helpers.

Integration role:
- Userspace management surface for the Phonet address/route database.

Risks:
- Capability checks require both `CAP_NET_ADMIN` and `CAP_SYS_ADMIN`.
- Route deletion deliberately leaves RCU sync and `dev_put()` sequencing explicit.

Study notes:
- This file makes the externally managed objects in `pn_dev.c` concrete: addresses are `IFA_LOCAL`, routes are `RTA_DST` + `RTA_OIF`.
