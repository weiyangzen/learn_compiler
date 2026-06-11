# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_metadata.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_metadata.h`
Public metadata buffer API for sensor embedded data. Core types are `ia_css_metadata_config` (input format + resolution), `ia_css_metadata_info` (resolved stride/size), and `ia_css_metadata` (layout + CSS address + exposure id). `ia_css_metadata_allocate/free` are ownership boundaries for metadata buffers; `static_assert` guards ABI size stability. Study note: this is host-facing only, but `exp_id` links metadata to frame/event tracking.
