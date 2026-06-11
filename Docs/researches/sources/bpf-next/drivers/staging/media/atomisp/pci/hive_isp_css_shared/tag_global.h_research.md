# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/tag_global.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/tag_global.h`
Shared tag ABI: constants for tag kinds and bit positions plus `struct sh_css_tag_descr`. Comments define the semantics of `num_captures`, `skip`, `offset`, and `exp_id`, including the mutual-exclusion rule for `exp_id`. Risk: the layout gives only 8 bits to each packed field, so callers must stay within that range or accept truncation.
