# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/eventq/interface/ia_css_eventq.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/eventq/interface/ia_css_eventq.h`
- Queue-level wrapper API for sending/receiving events through `ia_css_queue_t`.
- `ia_css_eventq_recv` returns decoded payload bytes; `ia_css_eventq_send` sends an event ID plus three payload bytes. The header documents expected `-EINVAL`, `-ENODATA`, and `-ENOBUFS` behavior.
- Integration note: this layer is intentionally thin; event encoding comes from `ia_css_event.h`, transport from `ia_css_queue.h`.
