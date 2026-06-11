# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_mmu.c

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_mmu.c`
Small MMU control layer: `ia_css_mmu_invalidate_cache()` pokes an SP DMEM flag at the firmware-provided `invalidate_tlb` address, and `sh_css_mmu_set_page_table_base_index()` programs every MMU instance then invalidates caches. Integration is direct HW/MMU coordination with the running SP; risk is hard dependency on firmware symbol correctness and the assumption that DMEM is only safe while SP is running.
