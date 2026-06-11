# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_morph.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_morph.h`
Allocator/free API for geometric distortion correction morph tables. Uses opaque `struct ia_css_morph_table` from `ia_css_types.h`, parameterized by width/height. Integration is through `ia_css_isp_config.morph_table`, where lifetime must outlive use because config comments say only pointers are copied. Risk is host ownership rather than deep-copy semantics.
