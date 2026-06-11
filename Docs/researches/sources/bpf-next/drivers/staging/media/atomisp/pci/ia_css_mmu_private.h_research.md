# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_mmu_private.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_mmu_private.h`
Private MMU programming hook. `sh_css_mmu_set_page_table_base_index(hrt_data)` sets the L1 page-table base after power-up and is documented as one-shot/protected afterward. Depends on `system_local.h` for `hrt_data`. Risk: base is an index, not necessarily a byte address, matching the hardware-property flag elsewhere.
