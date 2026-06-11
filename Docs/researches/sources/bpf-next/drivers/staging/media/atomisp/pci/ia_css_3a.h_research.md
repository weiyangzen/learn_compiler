# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_3a.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_3a.h`
Defines ISP-format and host-mapped 3A statistics structures plus translation/allocation APIs. Important symbols are `enum ia_css_3a_tables`, `struct ia_css_isp_3a_statistics`, `struct ia_css_isp_3a_statistics_map`, size macros, and the `static_assert` locking struct ABI to computed size. Risks: the ABI is pointer-size-sensitive, direct copies are discouraged by design, and callers must use the translation helpers rather than reinterpret raw ISP buffers.
