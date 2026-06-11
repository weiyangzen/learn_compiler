# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_zones.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_zones.h`
Purpose: inline helpers for conntrack zone selection and comparison. Important symbols are `nf_ct_zone()`, init/template/add helpers, directional zone checks, and equality helpers against flows/expectations. Dependencies are zones common definitions and conntrack core; integration role is keeping multi-tenant conntrack partitioning logic lightweight in call sites. Study note: when zones are disabled, all helpers collapse to the default zone semantics.
