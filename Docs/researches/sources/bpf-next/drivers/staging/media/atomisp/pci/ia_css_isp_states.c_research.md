# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_states.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_states.c`
Generated state initialization for kernels that require persistent ISP state memory. Each initializer reads `binary->info->mem_offsets.offsets.state`, then zeroes or calls a kernel-specific `ia_css_init_*_state()` into `IA_CSS_PARAM_CLASS_STATE` memory; `ia_css_kernel_init_state[]` is the dispatch table keyed by `enum ia_css_state_ids`. Integration point is binary startup/reset, not per-frame update. Risks: wrong offset bank or stale state table order would corrupt runtime filter history.
