# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/conversion/conversion_1.0/ia_css_conversion_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/conversion/conversion_1.0/ia_css_conversion_types.h`
Purpose: public config type for the conversion kernel. Important symbols: `struct ia_css_conversion_config`. Dependencies: none beyond integer types. Integration/risk: the documentation is sparse and dummy fields reduce readability; meaning must be derived from callers or ISP spec, not this header alone. Study: comment says deinterleave Bayer quad into ISYS format, so `en` probably gates that path.
