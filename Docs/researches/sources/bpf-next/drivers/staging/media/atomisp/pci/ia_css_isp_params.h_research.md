# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_params.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_params.h`
Generated declarations for the parameter system. `enum ia_css_parameter_ids` defines the stable index space consumed by `ia_css_kernel_process_param[]`, `config_changed[]`, and offset tables; `struct ia_css_memory_offsets` mirrors binary layout by memory bank (`dmem`, `vmem`, `hmem0`, `vamem0/1/2`). With `IA_CSS_INCLUDE_PARAMETERS`, it exposes all setter entry points plus `ia_css_get_configs()`/`ia_css_set_configs()` bulk helpers. Risk is tight coupling: any binary layout or enum reorder must be regenerated everywhere.
