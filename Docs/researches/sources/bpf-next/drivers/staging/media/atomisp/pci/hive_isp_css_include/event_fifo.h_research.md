# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/event_fifo.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/event_fifo.h`
Same wrapper pattern for the event FIFO/IRQ event bridge. It exposes `STORAGE_CLASS_EVENT_H/C` and switches between `event_fifo_public.h` and `event_fifo_private.h` via `__INLINE_EVENT__`. Study note: actual semantics are not here, so build configuration determines whether users see extern declarations or inline implementations.
