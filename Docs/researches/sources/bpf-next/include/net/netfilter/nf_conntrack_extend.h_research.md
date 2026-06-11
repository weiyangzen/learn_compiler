# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_extend.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_extend.h`
Purpose: generic extension framework for attaching optional state to `struct nf_conn`. Important symbols are `enum nf_ct_ext_id`, `struct nf_ct_ext`, existence/find/add helpers, and extension generation ID management. Dependencies are slab allocation and conntrack core; integration role is the common storage mechanism behind helper/NAT/accounting/timestamp/timeout/etc extensions. Risks/study notes: extension IDs are config-conditional, so enumeration layout varies by build; `gen_id` invalidation means some ext pointers can become unusable until confirmation.
