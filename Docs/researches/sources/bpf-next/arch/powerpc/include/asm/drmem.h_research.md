# Research: sources/bpf-next/arch/powerpc/include/asm/drmem.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/drmem.h`
Purpose: dynamic reconfiguration memory (DRMEM) logical memory block representation and iteration helpers. It models hotpluggable LMB metadata from device tree properties.
Key symbols/config: `struct drmem_lmb`, `struct drmem_lmb_info`, `for_each_drmem_lmb*` iterators, `struct of_drconf_cell_v1/v2`, `DRCONF_MEM_*`, reservation helpers, `walk_drmem_lmbs()`, `drmem_update_dt()`.
Integration/risk/study: Iteration intentionally calls `cond_resched()` every 16 elements because firmware interactions can be slow. Layouts of `of_drconf_cell_*` are externally defined DT ABIs.
