# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/uds/uds_1.0/ia_css_uds_param.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/uds/uds_1.0/ia_css_uds_param.h`
Defines host/SP config payloads for up/down scaling: both `ia_css_uds_config` and `sh_css_sp_uds_params` carry `crop_pos` plus `sh_css_uds_info`. The duplicated layout suggests one public/config struct and one SP-transferred struct with identical fields. Dependency is just `sh_css_uds.h`; study note: since layouts are mirrored manually, any future field drift would be ABI-dangerous.
