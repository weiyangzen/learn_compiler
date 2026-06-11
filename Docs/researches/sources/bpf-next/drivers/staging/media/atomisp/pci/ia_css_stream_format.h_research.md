# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream_format.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream_format.h`
Tiny format utility header. `ia_css_util_input_format_bpp()` maps `atomisp_input_format` plus two-pixels-per-clock mode to an effective bits-per-pixel. It depends directly on the platform header from the kernel include tree. This is foundational for buffer sizing and MIPI calculations, so format-table correctness matters.
