# Research: sources/bpf-next/include/uapi/linux/netfilter_arp/arp_tables.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_arp/arp_tables.h`
Purpose: ARP tables rule/table ABI. Important symbols: aliasing to `x_tables`, `struct arpt_arp`, `arpt_entry`, socket option numbers, get/replace/get_entries structs, `arpt_get_target`; depends on `netfilter_arp.h` and `x_tables.h`. Integration role: userspace builds full ARP firewall tables with match blobs and targets; risks/study notes: network-byte-order comments and required zeroed padding are explicit ABI requirements.
