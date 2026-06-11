# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_pipe_public.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_pipe_public.h`
Public CSS pipe API and user-visible configuration model. `ia_css_pipe_config` defines mode/version, input/output resolutions, DVS/TNR/DZ toggles, and a pointer to `ia_css_isp_config`; `ia_css_pipe_info` reports resolved output/grid/shading info after creation. Major operations are create/destroy/info, ISP config update, IRQ mask control, buffer enqueue/dequeue, optional BCI scaler LUT override, DVS capability query, and output-format override. Risks: several comments mark deprecated or mode-specific behavior, and many fields are only meaningful on certain ISP generations.
