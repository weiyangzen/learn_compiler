# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn.host.c`
Purpose: programs fixed-pattern-noise reduction enable/shift and configures DMA layout for the FPN table frame. Important symbols: `ia_css_fpn_encode`, `ia_css_fpn_dump`, `ia_css_fpn_config`, `ia_css_fpn_configure`. Dependencies: frame/binary APIs, DMA config, `FPN_BITS_PER_PIXEL`, `DIV_ROUND_UP`. Integration/risk: enable is inferred from `from->data != NULL` rather than public `enabled`; `configure` synthesizes a packed-by-2 frame-info variant, so table geometry is not the same as source-frame geometry. Study: this is another good example of host-side frame-info rewriting before `ia_css_configure_*`.
