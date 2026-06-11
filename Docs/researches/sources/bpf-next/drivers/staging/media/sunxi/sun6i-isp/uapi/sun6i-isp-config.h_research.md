# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/uapi/sun6i-isp-config.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/uapi/sun6i-isp-config.h`
Purpose: user-visible parameter/configuration ABI for Sun6i ISP metadata buffers.

- Important symbols: `V4L2_META_FMT_SUN6I_ISP_PARAMS` defines a custom metadata fourcc; `SUN6I_ISP_MODULE_BAYER` and `SUN6I_ISP_MODULE_BDNF` gate which parameter blocks are active; `struct sun6i_isp_params_config` packs Bayer offset/gain settings and BDNF thresholds/coefficient arrays.
- Dependencies: fixed-width UAPI types from `<linux/types.h>` and V4L2 fourcc macro usage.
- Integration role: userspace can submit ISP parameter blobs in a stable layout, likely through the params sink pad declared in `sun6i_isp_proc.h`.
- Risks: this is UAPI, so field order and sizes are effectively frozen; only two module bits are defined here, which means extending controls requires careful backward-compatible layout changes.
- Study notes: Bayer and BDNF fields align with register groups exposed in `sun6i_isp_reg.h`, suggesting straightforward field-to-register programming.
