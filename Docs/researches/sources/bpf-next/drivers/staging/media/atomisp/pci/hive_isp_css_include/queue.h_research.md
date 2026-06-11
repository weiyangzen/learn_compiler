# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/queue.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/queue.h`
Queue wrapper shared across cells. It includes `queue_local.h` and, in non-inline mode, pulls `ia_css_queue.h` rather than the commented-out `queue_public.h`; inline mode uses `queue_private.h`. Study note: the public queue surface is intentionally delegated to another header, so tracing queue APIs requires following that indirection.
