# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_shading.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_shading.h`
Allocator/free API for shading tables. `ia_css_shading_table_alloc()` and `_free()` manage opaque `struct ia_css_shading_table` used by lens shading correction. Like morph tables, these are referenced via pointers in `ia_css_isp_config`, so caller lifetime matters. Study note: actual shading semantics are in `ia_css_types.h`.
