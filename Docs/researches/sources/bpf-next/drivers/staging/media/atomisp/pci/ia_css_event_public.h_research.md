# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_event_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_event_public.h`
Defines host-visible CSS event types as bitmasks, the `struct ia_css_event` payload, and PSYS/ISYS dequeue APIs. The comments explicitly warn that event enums must stay synchronized with multiple firmware/internal files, and they explain exposure-ID semantics and ISR safety differences between PSYS and ISYS queues. Risks: event values are not ordinal enums but bit flags, and ABI drift here would break host/SP event translation.
