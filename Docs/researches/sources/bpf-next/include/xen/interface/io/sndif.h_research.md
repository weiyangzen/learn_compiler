# Research: sources/bpf-next/include/xen/interface/io/sndif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/sndif.h`
Purpose: para-virtual sound protocol covering XenStore negotiation, PCM format advertisement, stream control, buffer sharing, and async position events. Important symbols are `XENSND_PROTOCOL_VERSION`, `XENSND_PCM_FORMAT_*` plus string names, `XENSND_OP_*`, `XENSND_EVT_CUR_POS`, XenStore field-name constants, request/response/event structs, `DEFINE_RING_TYPES(xen_sndif, ...)`, and event-page helpers; dependencies are `ring.h`, `grant_table.h`, and `XEN_PAGE_SIZE`. Risks/study notes: packet size is fixed at `64` bytes, open requests create a shared buffer via a chained page directory, capability negotiation is split across XenStore and `XENSND_OP_HW_PARAM_QUERY`, and reconnect/recovery logic is explicitly complex when backend failure occurs.
