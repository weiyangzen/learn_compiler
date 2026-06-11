# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isp_param/src/isp_param.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isp_param/src/isp_param.c`
- Implements descriptor setters/getters plus allocation, teardown, firmware offset initialization, DDR copy, and the “enable pipeline” control write.
- `ia_css_isp_param_allocate_isp_parameters` allocates host memory with `kvcalloc` and non-`PARAM` CSS buffers with `hmm_alloc`; `ia_css_init_memory_interface` mirrors sizes and only assigns CSS addresses for non-`PARAM` classes; `ia_css_isp_param_copy_isp_mem_if_to_ddr` pushes host images to DDR with `hmm_store`.
- Risks/study notes: behavior depends on class-specific ownership rules, especially that `PARAM` class keeps host addresses only. `ia_css_isp_param_enable_pipeline` blindly clears the first DMEM word per protocol, so it is tightly coupled to firmware layout assumptions.
