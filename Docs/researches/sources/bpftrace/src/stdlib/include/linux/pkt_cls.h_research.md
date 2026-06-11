# Research: sources/bpftrace/src/stdlib/include/linux/pkt_cls.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/pkt_cls.h`
- Purpose: traffic-control UAPI for classifiers and actions, including police, u32, route, fw, flow, basic, cgroup, BPF, flower, matchall, and ematch structures/constants.
- Important symbols: action attrs (`TCA_ACT_*`), action return codes (`TC_ACT_*`), extended action encoding (`TC_ACT_JUMP`, `TC_ACT_GOTO_CHAIN`), action IDs (`enum tca_id`), policing structs/enums (`tc_police`, `TCA_POLICE_*`), classifier flags, u32 helpers and structs (`TC_U32_*`, `tc_u32_sel`), classifier attribute enums for flow/basic/cgroup/BPF/flower/matchall, extensive `TCA_FLOWER_*` key set, and ematch structs/macros.
- Dependencies: `linux/types.h`, `linux/pkt_sched.h`.
- Integration role: wire-format and constant definitions for tc netlink configuration, especially complex classifier matching and offload interaction.
- Risks/study notes: flower and ematch sections are especially ABI-dense; many attributes are endian-tagged (`__be*`) or nested; extended action opcodes encode value and opcode in one integer, so callers must mask correctly.
