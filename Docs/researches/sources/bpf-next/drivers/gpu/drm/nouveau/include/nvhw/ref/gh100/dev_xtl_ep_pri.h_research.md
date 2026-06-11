# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_xtl_ep_pri.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_xtl_ep_pri.h`
Defines only the `NV_EP_PCFGM` register-domain range for GH100 endpoint PCIe config/private space. It is a region identifier rather than a field catalog, so its integration role is address-space selection; study note is that code must pair it with other headers or hardcoded offsets, since this file alone cannot drive register programming.
