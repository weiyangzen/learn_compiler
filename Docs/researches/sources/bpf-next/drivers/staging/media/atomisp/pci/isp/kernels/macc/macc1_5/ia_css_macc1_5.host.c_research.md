# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5.host.c`
Purpose: encodes MACC1.5 exponent and repacks the 16-axis 2x2 matrices into VMEM order using a shuffle index map. Important symbols: `default_macc1_5_config`, `ia_css_macc1_5_encode`, `ia_css_macc1_5_vmem_encode`, `idx_map`. Dependencies: VMEM param layout and table/type headers, optional debug. Integration/risk: VMEM packing order is nontrivial and hardware-specific; the `idx_map` is the key ABI detail. Study: compare with MACC1.0, which exposes only the scalar exponent in provided sources and keeps table defaults elsewhere.
