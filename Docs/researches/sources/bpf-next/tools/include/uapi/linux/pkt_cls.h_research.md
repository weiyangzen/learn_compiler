# Research: sources/bpf-next/tools/include/uapi/linux/pkt_cls.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/pkt_cls.h`
- Purpose: traffic-control classifier/action UAPI for tc filters, action attributes, and classifier-specific configuration payloads.
- Important symbols: action result codes `TC_ACT_*`, extended actions `TC_ACT_JUMP`/`TC_ACT_GOTO_CHAIN`, `struct tc_police`, classifier attribute enums for `u32`, `route4`, `fw`, `flow`, `basic`, `cgroup`, `bpf`, `flower`, `matchall`, ematch structs and flags.
- Dependencies: `<linux/types.h>`, `<linux/pkt_sched.h>`; `tc_gen` macro expands common action fields.
- Integration role: used by rtnetlink `RTM_NEWTFILTER`/`RTM_NEWACTION` payload construction and decoding in tc/iproute2-style tooling.
- Risks: many enums are netlink attribute IDs, so ordering matters; flexible-array structs (`tc_u32_sel`, `tc_u32_pcnt`) require careful length accounting; flower encap options are nested and easy to misparse.
- Study notes: this file pairs with `rtnetlink.h` control messages and `pkt_sched.h` queueing definitions; BPF classifier/action parts reuse tc action conventions.
