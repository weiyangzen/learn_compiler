# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_properties.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_properties.h`
Hardware capability query surface. `struct ia_css_properties` currently reports `gdc_coord_one`, whether MMU L1 base is an index (`l1_base_is_index`), and `vamem_type`; `ia_css_get_properties()` fills it. Integration is with low-level code that must interpret addresses or VAMEM layout correctly. Small API, but ABI-sensitive.
