# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_configs.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_configs.h`
Declares configuration IDs, the DMEM offset table layout, and, when `IA_CSS_INCLUDE_CONFIGURATIONS` is defined, includes many kernel-specific host config headers and prototypes for configuration writers. This header is the schema linking binary memory-offset metadata to concrete config packers. Risk: enum/struct ordering is ABI-like, and public surface changes with a preprocessor macro.
