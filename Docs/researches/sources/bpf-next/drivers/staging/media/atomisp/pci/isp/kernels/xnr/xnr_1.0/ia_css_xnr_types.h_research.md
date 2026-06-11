# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr_types.h`
Public XNR 1.0 tuning/types header: declares table sizes for two VAMEM variants, the discriminated `ia_css_xnr_table`, and scalar `ia_css_xnr_config.threshold`. It documents that the driver typically need not set the table because CSS supplies defaults. Risk is platform coupling: table union layout and `enum ia_css_vamem_type` must match hardware generation.
