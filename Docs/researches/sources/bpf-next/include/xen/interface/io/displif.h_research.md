# Research: sources/bpf-next/include/xen/interface/io/displif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/displif.h`
Purpose: large para-virtual display protocol definition covering XenStore negotiation, control ring requests/responses, and async event delivery. Important symbols include protocol version `XENDISPL_PROTOCOL_VERSION[_INT]`, `XENDISPL_OP_*`, `XENDISPL_EVT_PG_FLIP`, XenStore field-name constants, buffer/page-directory structs, `xendispl_{req,resp,evt}`, `DEFINE_RING_TYPES(xen_displif, ...)`, and event-page macros; dependencies are `ring.h`, `grant_table.h`, and `XEN_PAGE_SIZE`. Risks/study notes: the protocol is fixed-width (`64`-byte packets), uses user-chosen nonzero cookies as object identities, reserves connector `0` for global requests, gates `GET_EDID` on protocol v2+, and relies heavily on exact XenStore setup and multi-page grant-directory chaining.
