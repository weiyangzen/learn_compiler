# Research: sources/bpf-next/include/net/mip6.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mip6.h`
Purpose: minimal Mobile IPv6 mobility-header definition header. Important symbols are packed `struct ip6_mh` and mobility message type constants (`IP6_MH_TYPE_*`). Dependencies are skb and socket headers but the visible content is protocol-format only; integration role is shared parsing/identification of IPv6 mobility headers. Risks/study notes: the struct is packed and uses a flexible array for type-specific payload, so callers must bounds-check externally.
