# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_legacy.h

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_legacy.h`
Compatibility layer for the older CSS pipe API: defines legacy `enum ia_css_pipe_id`, `ia_css_pipe_extra_config`, legacy creation helpers, and deprecated entry points like `sh_css_set_black_frame()` and ISP2400-only `sh_css_enable_cont_capt()`. Integration is transitional/backward-compatible control flow, so study notes should treat it as API glue rather than new design.
