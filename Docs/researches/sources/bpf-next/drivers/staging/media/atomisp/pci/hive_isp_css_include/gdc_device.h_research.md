# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/gdc_device.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/gdc_device.h`
Wrapper for the GDC device API, with the usual `system_local.h`/`gdc_local.h` dependency and `__INLINE_GDC__`-controlled inclusion of `gdc_public.h` or `gdc_private.h`. Its visible purpose is namespace separation because `gdc.h` already exists. Risk is low here, but consumers must know which build mode provides inline definitions.
