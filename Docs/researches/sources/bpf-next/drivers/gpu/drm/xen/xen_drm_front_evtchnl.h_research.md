# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_evtchnl.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_evtchnl.h`
- Purpose: declares event-channel state, ring types, and transport APIs.
- Important symbols: `GENERIC_OP_EVT_CHNL`, enums for channel state/type, `struct xen_drm_front_evtchnl`, `struct xen_drm_front_evtchnl_pair`, and create/publish/flush/free APIs.
- Dependencies: Xen ring/display ABI headers, Linux completion/type headers.
- Integration role: shared transport contract across frontend core and interrupt code.
- Risks: a single `u16 evt_id/evt_next_id` pair multiplexes either request IDs or event IDs depending on channel type, which is compact but easy to misuse.
- Study notes: request channels own a completion and a mutex serializer; event channels only own an event page.
