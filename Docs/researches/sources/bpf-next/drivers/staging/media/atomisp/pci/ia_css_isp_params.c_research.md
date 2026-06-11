# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_params.c

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_params.c`
Generated host-side ISP parameter marshaling. Main role is to copy fields from `struct ia_css_isp_parameters` into per-binary DMEM/VMEM/VAMEM slots using offsets from `stage->binary->info->mem_offsets`, then mark `isp_params_changed` plus `isp_mem_params_changed[pipe_id][stage_num][mem]` so later commit code knows which memories need upload. `ia_css_kernel_process_param[]` is the ABI-critical dispatch table: its order must match `enum ia_css_parameter_ids`. The second half is generated get/set accessors for each config block; setters only copy host config and flip `config_changed[...]`, with shared backing for some IDs (`nr` updates both `BNR` and `NR`; `s3a` updates `BH` and `S3A`; SDIS setters fan out across four IDs). Risks: table order drift vs enum/order in generated offsets, silent no-op when `size==0`, and partial kernels like `aa`, `uds`, `bds` that write fields directly instead of using a dedicated encoder.
