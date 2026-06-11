# Research: sources/bpf-next/include/uapi/linux/fib_rules.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fib_rules.h`
- Purpose: routing policy rule UAPI used with rtnetlink for FIB/rule management.
- Important symbols: `struct fib_rule_hdr`, UID/port range structs, rule flags (`FIB_RULE_*`), rule attribute enum `FRA_*`, and rule actions `FR_ACT_*`.
- Dependencies/integration/risk: includes `<linux/rtnetlink.h>` and `<linux/types.h>`; attribute IDs and action values are rtnetlink ABI. Study note: several attributes extend classic policy routing with UID, L4 ports, DSCP, and flowlabel matching.
