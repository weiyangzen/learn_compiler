# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_states.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_states.h`
Generated state metadata header. `enum ia_css_state_ids` names the kernels with persistent state, and `struct ia_css_state_memory_offsets` describes where each state blob lives in VMEM or DMEM. Under `IA_CSS_INCLUDE_STATES` it exports `ia_css_kernel_init_state[]` for startup code. This is the state-side analogue of `ia_css_isp_params.h`, so generator consistency matters.
