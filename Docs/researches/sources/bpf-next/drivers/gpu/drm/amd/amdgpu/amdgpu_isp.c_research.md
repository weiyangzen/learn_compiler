# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.c`
Provides the ISP IP-block glue: early version selection (`4.1.0` vs `4.1.1`), firmware loading through PSP, basic hw init/fini/suspend/resume forwarding, and exported buffer-allocation helpers for an external V4L2/MFD ISP device. The exported helpers create GTT-backed BOs usable by ISP firmware or imported dmabufs.

It depends on `amdgpu_isp` function tables, PSP firmware infrastructure, `mfd_cell` platform data, and BO allocation helpers. Integration role is to bridge DRM-owned GPU memory management with a separate ISP child device. Risks/study notes: unsupported IP versions fail hard in `isp_early_init()`, clock/power gating hooks are placeholders returning success, and `isp_kernel_buffer_alloc()` checks `!cpu_addr` instead of `!*cpu_addr`, so post-allocation validation is weak.
