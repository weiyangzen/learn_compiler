# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_helper.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_helper.h`
Purpose: conntrack helper registration and helper-extension definitions. Important symbols are helper flags/name constants, `struct nf_conntrack_helper`, `struct nf_conn_help`, registration/lookup/assign/invoke APIs, NAT-helper registry, and helper-expectfn infrastructure. Dependencies are conntrack core/extend/expect plus modules/refcounting; integration role is the programmable layer that understands higher-level protocols and establishes expectations/NAT interactions. Risks/study notes: helper-private data is fixed at 32 bytes and compile-time checked; user-space helpers and NAT helper modules are both represented here, so lifetime and module refs matter.
