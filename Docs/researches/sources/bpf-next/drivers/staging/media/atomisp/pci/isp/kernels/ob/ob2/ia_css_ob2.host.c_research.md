# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob2/ia_css_ob2.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob2/ia_css_ob2.host.c`
Purpose: encodes OB2 fixed black levels with simple fixed-point fitting and optional debug. Important symbols: `default_ob2_config`, `ia_css_ob2_encode`, optional dump/debug. Dependencies: fixed-point helpers, Bayer bit constant, debug support. Integration/risk: only fixed-level mode exists here, unlike OB1’s modeful raster/fixed behavior. Study: OB2 is the simpler ISP2.6.1 optical-black path.
