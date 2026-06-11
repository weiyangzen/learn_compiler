# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/ifmtr/interface/ia_css_ifmtr.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/ifmtr/interface/ia_css_ifmtr.h`
- Public interface for input formatter configuration and Bayer-order crop adjustments.
- Exposes `ia_css_ifmtr_lines_needed_for_bayer_order`, `ia_css_ifmtr_columns_needed_for_bayer_order`, and `ia_css_ifmtr_configure`; also exports the global workaround flag `ifmtr_set_if_blocking_mode_reset`.
- Integration note: this header ties stream configuration to selected binary/input-buffer assumptions.
