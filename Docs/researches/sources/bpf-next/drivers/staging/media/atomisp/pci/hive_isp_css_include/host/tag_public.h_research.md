# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/tag_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/tag_public.h`
Declares tag descriptor creation and 32-bit encoding helpers for continuous capture tagging. It integrates with `struct sh_css_tag_descr` from shared headers and likely feeds firmware-visible metadata. Study note: the actual bit layout lives in `tag_global.h`/`tag.c`, so this is just the public façade.
