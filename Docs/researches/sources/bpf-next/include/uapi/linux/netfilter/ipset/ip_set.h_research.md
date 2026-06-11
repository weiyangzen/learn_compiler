# Research: sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set.h`
- Purpose: Main ipset userspace ABI: protocol versioning, command/attribute enums, error codes, flag spaces, set identifiers, and legacy `SO_IP_SET` ioctl request structs.
- Important symbols/deps: Defines `IPSET_PROTOCOL`, `IPSET_MAXNAMELEN`, `enum ipset_cmd`, command attrs, CADT/ADT attrs, error enums, command/CADT/create flags, `ip_set_id_t`, counter-match structs, and socket-op request wrappers.
- Integration/risk/study notes: This is a dense netlink schema with overlapping attribute spaces for create/add/del/test operations; study command-level vs element-level flags carefully, since bit positions are reused in different namespaces.
