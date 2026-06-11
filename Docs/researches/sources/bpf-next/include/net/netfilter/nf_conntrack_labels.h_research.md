# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_labels.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_labels.h`
Purpose: conntrack label extension definitions and helpers. Important symbols are `NF_CT_LABELS_MAX_SIZE`, `struct nf_conn_labels`, lookup/add helpers, replacement API, and get/put usage accounting. Dependencies are conntrack core/extend, netns, UAPI connlabel limits; integration role is optional bitset tagging of conntrack entries for policy/matching. Risks/study notes: this header intentionally avoids `nf_ct_ext_find()` in one helper because flow dissector cannot depend on conntrack symbols; allocation is gated by `labels_used`.
