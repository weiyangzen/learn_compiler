# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_drv.h

Source group: `group-001802-4fbb8c106b7d`
Grouped report: `Docs/researches/groups/group-001802-4fbb8c106b7d_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_drv.h`
- Shared Rockchip DRM glue header: defines output-mode constants, device limits (`ROCKCHIP_MAX_*`), `ROCKCHIP_OUTPUT_DSI_DUAL`, and the Rockchip-specific CRTC state extension `struct rockchip_crtc_state`.
- Key integration types are `struct rockchip_drm_private` for IOMMU/MM management, `struct rockchip_encoder` for encoder endpoint routing, and helper casts like `to_rockchip_crtc_state()` / `to_rockchip_encoder()`.
- Dependencies are core DRM, component, I2C, module, and IOMMU/device plumbing; this header is the contract joining VOP/VOP2/encoders to the DRM master. Risk/study note: many fields are hardware-policy state (`output_mode`, `bus_format`, `color_space`, AFBC flags) and are populated across encoder and CRTC atomic paths, so state flow matters.
