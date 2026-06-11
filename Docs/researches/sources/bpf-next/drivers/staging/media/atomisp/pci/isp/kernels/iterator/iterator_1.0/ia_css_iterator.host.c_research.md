# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/iterator/iterator_1.0/ia_css_iterator.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/iterator/iterator_1.0/ia_css_iterator.host.c`
Purpose: fills iterator ISP config with frame/SP metadata and DVS envelope, plus a higher-level binary configuration helper. Important symbols: `default_config`, `ia_css_iterator_config`, `ia_css_iterator_configure`, frame/resolution conversion helpers. Dependencies: frame/binary APIs, `ia_css_isp_configs.h`. Integration/risk: preview-mode special case mutates output dimensions when `vf_downscale_log2 > 0`, compensating for earlier binary-info quirks; behavior is pipeline-mode-sensitive. Study: this file bridges host frame descriptors into SP-visible iteration metadata rather than tuning algorithm parameters.
