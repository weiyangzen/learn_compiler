# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/conversion/conversion_1.0/ia_css_conversion.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/conversion/conversion_1.0/ia_css_conversion.host.h`
Purpose: declaration header for conversion config encoding. Important symbols: `default_conversion_config`, `ia_css_conversion_encode`. Dependencies: `ia_css_conversion_types.h`, `ia_css_conversion_param.h`. Integration/risk: straight public-to-ISP mapping with no validation. Study: look for actual callers to determine what `en` and dummy words mean in practice.
