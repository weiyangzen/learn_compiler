# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf.host.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf.host.c`
Implements viewfinder decimation configuration. `ia_css_vf_config()` copies downscale bits, conditionally converts `ia_css_frame_info` into SP info, configures DMA, and rejects non-divisible vector packing; `sh_css_vf_downscale_log2()` computes the largest legal power-of-two downscale that does not undershoot requested VF width while respecting `ia_css_binary_max_vf_width()`; `ia_css_vf_configure()` ties binary capabilities to VF frame info and updates `raw_bit_depth`. Dependencies include frame helpers, DMA config, binary info, and `atomisp_dev` logging. Risks: `size` is unused, divisibility assumptions are explicit, and downscale selection is width-only except for later max-width checks.
