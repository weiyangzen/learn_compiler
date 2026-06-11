# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_log.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_log.h`
Purpose: NFLOG packet/configuration wire format. Important symbols: packet header/timestamp/hw structs, `NFULA_*` packet attrs, config command/mode structs, `NFULNL_COPY_*`, config flags; depends on `nfnetlink.h`. Integration role: userspace log daemons consume packet metadata/payload and configure queue behavior; risks/study notes: packed structs and VLAN nested attrs are wire-format sensitive.
