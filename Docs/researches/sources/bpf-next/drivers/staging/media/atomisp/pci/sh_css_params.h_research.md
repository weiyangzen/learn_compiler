# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_params.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_params.h`
Purpose: central host-side declaration point for ISP parameter storage and parameter-to-DDR helper APIs in the AtomISP CSS stack. The key type is `struct ia_css_isp_parameters`, a very large aggregate covering per-stage UDS params, many algorithm tables/configs, per-pipe DPC/DVS variants, change-tracking booleans, DDR pointer maps, and an `isp_parameters_id` used to correlate applied configs with frames.

Important symbols/configuration: `SH_CSS_MAX_STAGES`, `IA_CSS_PIPE_ID_NUM`, `IA_CSS_NUM_MEMORIES`, `config_changed[]`, `isp_mem_params_changed[][][]`, deprecated `dvs_6axis_config`/`shading_settings` fields, and default GDC LUT APIs (`sh_css_params_map_and_store_default_gdc_lut`, `sh_css_pipe_get_pp_gdc_lut`). Dependencies are heavy on CSS binary/pipeline/type headers plus kernel-specific param/table structs.

Integration role: this is the ABI-like state carrier between pipeline setup, parameter generation, and SP/ISP memory initialization. Risks/study notes: the struct mixes owned values and raw pointers, contains temporary/deprecated compatibility fields, and uses many parallel “changed” flags that are easy to desynchronize from actual payload updates.
