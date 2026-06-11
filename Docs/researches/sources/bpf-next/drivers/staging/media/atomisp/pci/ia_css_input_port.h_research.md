# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_input_port.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_input_port.h`
Defines input-port selection and CSI-2 compression settings. Important symbols are backward-compatibility macros mapping legacy CSS API names to `MIPI_PORT*_ID`, `enum ia_css_csi2_compression_type`, `struct ia_css_csi2_compression`, and `struct ia_css_input_port`. Risks are mostly API migration related: the compatibility macros are marked for removal, and compression fields are only meaningful when compression is enabled.
