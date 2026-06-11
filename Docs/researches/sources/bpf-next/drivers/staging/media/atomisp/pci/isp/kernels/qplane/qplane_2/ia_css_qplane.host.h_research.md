# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane.host.h`
Purpose: declaration header for qplane ISP config helpers. Important symbols: `ia_css_qplane_config`, `ia_css_qplane_configure`. Dependencies: frame/binary headers, qplane param/type headers. Integration/risk: `sh_css_sp_pipeline` is only forward-exposed indirectly; comment explains why a full include is avoided in some contexts. Study: qplane is another output/input transport-stage helper, not an image-processing tuner.
