# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3.host.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3.host.c`
Main XNR3 encoder. It converts host sigma/coring/blending values into ISP fixed-point params using `compute_alpha()`, `compute_coring()`, and `compute_blending()`, derives per-brightness diffs over `XNR_FILTER_SIZE`, clamps to SIMD element range, and also fills VMEM lookup vectors by tiling static `x/a/b/c` tables across four shuffle blocks. Dependencies include `roundup_pow_of_two`, clamp/min/max helpers, and ISP vector width constants. Risks: the fixed lookup tables contain unexplained magic numbers, assertions protect monotonicity only in debug builds, and sign inversion in blending is subtle but intentional.
