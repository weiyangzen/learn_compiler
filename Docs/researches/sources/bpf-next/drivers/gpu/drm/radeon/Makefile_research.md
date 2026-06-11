# Research: sources/bpf-next/drivers/gpu/drm/radeon/Makefile

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/Makefile`
- Build graph for the Radeon driver, including host-tool generation of register safety headers.
- Important symbols/config: `hostprogs := mkregtable`; generated `*_reg_safe.h` files depend on `reg_srcs/*`; `radeon-y` spans display, PM, CS, VM, UVD/VCE, DMA, PRIME, and ASIC-family files; optional objects depend on `MMU_NOTIFIER`, `DRM_FBDEV_EMULATION`, `VGA_SWITCHEROO`, and `ACPI`.
- Integration role: exposes Radeon’s architecture split and the fact that some binary-tooling-relevant headers are generated during build.
- Risk/study note: the generated safe-register headers are part of command submission validation, so build reproducibility for `mkregtable` matters.
