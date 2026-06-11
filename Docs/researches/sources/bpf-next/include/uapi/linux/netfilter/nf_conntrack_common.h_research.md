# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_common.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_common.h`
- Purpose: Shared conntrack UAPI for connection states, status bits, events, and expectation flags.
- Important symbols/deps: `enum ip_conntrack_info`, state-bit macros `NF_CT_STATE_*`, `enum ip_conntrack_status`, event enums, and expectation flags.
- Integration/risk/study notes: Userspace and kernel share many statuses, but some values differ under `__KERNEL__`; comments around immutable bits and offload/template semantics are important for tooling that inspects conntrack state.
