# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_binarydesc.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/camera/pipe/src/pipe_binarydesc.c`
**Purpose:** implements binary descriptor construction for copy, preview, video, primary, GDC/ANR sub-stages, and BDS-factor calculation. **Key symbols/config:** `pipe_binarydesc_get_offline()`, `bds_factors_list`, `binarydesc_calculate_bds_factor()`, and the `ia_css_pipe_get_*_binarydesc()` family. **Deps/integration:** central planning layer combining `ia_css_pipe` config, stream format/BPP helpers, DVS/DZ flags, online/offline mode, and output frame shapes before binary lookup. **Risks/study notes:** many helpers mutate `in_info/out_info/bds_out_info` in place and encode policy decisions like “YUV input falls back to COPY mode”; BDS selection tolerates only predefined factors and a fixed rounding margin, so resolution edge cases can fail with `-EINVAL`.
