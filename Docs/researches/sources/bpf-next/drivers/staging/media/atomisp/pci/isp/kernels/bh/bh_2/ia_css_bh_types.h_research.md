# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_types.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_types.h`
BH public table/type definitions. It derives table sizes from histogram macros and defines color-plane indices (`R/G/B/Y`) plus `struct ia_css_bh_table`. Used by decode code and 3A consumers. Key study note: table sizing is intentionally tied to HMEM constants, not standalone.
