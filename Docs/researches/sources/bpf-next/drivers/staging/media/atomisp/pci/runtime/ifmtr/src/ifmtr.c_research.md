# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/ifmtr/src/ifmtr.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/ifmtr/src/ifmtr.c`
- Computes input-formatter register/config state from stream settings, binary metadata, pixel format, 1ppc/2ppc mode, cropping, left padding, and continuous/raw-copy behavior.
- Key routines: `ia_css_ifmtr_configure`, `ifmtr_start_column`, `ifmtr_input_start_line`, and `ifmtr_set_if_blocking_mode`. The implementation branches heavily on `enum atomisp_input_format` and programs SP-visible IF configs through `sh_css_sp_set_if_configs`.
- Risks/study notes: this is dense format arithmetic with many magic relationships (`deinterleaving`, `buffer_height`, `buf_offset_*`, `line_width`). The global one-time reset in `ifmtr_set_if_blocking_mode_reset` is explicitly called out as problematic for streams started independently, so multi-stream sequencing deserves scrutiny.
