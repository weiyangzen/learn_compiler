# Research: sources/bpf-next/drivers/gpu/drm/clients/Kconfig

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/clients/Kconfig`
- Purpose: Kconfig surface for in-kernel DRM clients, especially fbdev emulation and the newer boot logger client.
- Important symbols/config: `DRM_CLIENT_LIB` and `DRM_CLIENT_SELECTION` gate library/client setup; `DRM_FBDEV_EMULATION`, `DRM_FBDEV_OVERALLOC`, and `DRM_FBDEV_LEAK_PHYS_SMEM` tune fbdev behavior; `DRM_CLIENT_LOG` enables logger client; choice between `DRM_CLIENT_DEFAULT_FBDEV` and `DRM_CLIENT_DEFAULT_LOG` feeds string `CONFIG_DRM_CLIENT_DEFAULT`.
- Dependencies/integration/risk/study notes: depends on `DRM`; role is compile-time policy for `drm_client_setup.c`; risks center on legacy fbdev compatibility, unsafe `LEAK_PHYS_SMEM`, and default-client behavior changing boot/runtime UX.
