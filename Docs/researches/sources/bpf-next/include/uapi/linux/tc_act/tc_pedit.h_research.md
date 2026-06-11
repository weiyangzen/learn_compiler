# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_pedit.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_pedit.h`
Purpose: tc packet-editor action ABI. Important symbols: attribute enums for legacy and extended key formats, header-type and command enums, `struct tc_pedit_key`, and flexible-array `struct tc_pedit_sel` annotated with `__counted_by(nkeys)`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink clients describe masked field edits relative to protocol headers. Risks/study: legacy “network” header type is preserved for compatibility, and flexible key arrays plus offsets/shifts make parser correctness important.
