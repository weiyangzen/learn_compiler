# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/event/interface/ia_css_event.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/event/interface/ia_css_event.h`
- Minimal interface for software-event packing/unpacking between host/SP-visible queues.
- Key API: `ia_css_event_encode(u8 *in, u8 nr, uint32_t *out)` and `ia_css_event_decode(u32 event, uint8_t *payload)`; it pulls payload-count/macro definitions from `sw_event_global.h`.
- Study note: this header defines only the transport codec, not queueing or event semantics; consumers must know payload layout conventions separately.
