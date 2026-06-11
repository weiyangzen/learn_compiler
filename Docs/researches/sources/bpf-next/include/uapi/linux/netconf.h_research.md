# Research: sources/bpf-next/include/uapi/linux/netconf.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netconf.h`
- Purpose: Netlink UAPI for per-interface/default network configuration queries and updates.
- Important symbols/deps: `struct netconfmsg`, `NETCONFA_*` attrs, and special ifindex selectors `NETCONFA_IFINDEX_ALL` / `DEFAULT`.
- Integration/risk/study notes: Compact schema header; the main risk is misinterpreting special negative ifindex values that switch between “all” and “default” scopes.
