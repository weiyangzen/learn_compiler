# Research: sources/bpf-next/include/uapi/linux/xfrm.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/xfrm.h`
Purpose: very large netlink/UAPI surface for IPsec/XFRM state, policy, lifetime, replay, algorithms, marks, offload, migration, defaults, and multicast groups. Important symbols include `xfrm_address_t`, `xfrm_id`, selectors, lifetime structs, replay structs, algorithm payload structs, message enums `XFRM_MSG_*`, attribute enums `XFRMA_*`, SA/policy/user message structs, offload/default-policy structs, and nlgroup enums. Dependencies: `linux/in6.h`, `linux/types.h`, `linux/stddef.h`; integration role is the central userspace control plane for kernel IPsec. Risks: size stability is explicitly critical, many structs include flexible arrays, and numerous enums/flags cross-reference each other.
