# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp_types.h`
Purpose: public DPC tuning config. Important symbols: `struct ia_css_dp_config` with threshold, gain, and per-color gains `gr/r/b/gb`. Dependencies: none beyond fixed-point typedefs. Integration/risk: public comments describe threshold/gain semantics, but cross-color gains are undocumented except by type comment. Study: these raw color gains feed the ratio math in the encoder.
