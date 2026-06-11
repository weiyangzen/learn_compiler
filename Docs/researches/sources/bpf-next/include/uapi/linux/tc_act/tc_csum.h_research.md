# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_csum.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_csum.h`
Purpose: tc checksum-update action ABI. Important symbols: `TCA_CSUM_*` attrs, `TCA_CSUM_UPDATE_FLAG_*` bitmask selecting which headers to recompute, and `struct tc_csum { tc_gen; __u32 update_flags; }`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace declares per-packet checksum repair actions. Risks/study: update flags are combinable bitmasks and the meaning is protocol-specific.
