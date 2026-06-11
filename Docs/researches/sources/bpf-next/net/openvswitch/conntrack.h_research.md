# Research: sources/bpf-next/net/openvswitch/conntrack.h

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/conntrack.h`
Purpose: compile-time interface for OVS conntrack support, with real declarations when conntrack is enabled and stubs otherwise. Important symbols: `ovs_ct_*` API prototypes, `CT_SUPPORTED_MASK`, and exported `dp_ct_limit_genl_family` under conncount builds. Dependencies/integration: included by `datapath.h` and action paths so callers can compile cleanly across kernel config variants. Risks/study notes: stubbed `ovs_ct_execute()` frees the skb and returns `-ENOTSUPP`, so callers must treat the packet as consumed on failure paths exactly as the enabled implementation does.
