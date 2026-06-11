# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dev.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dev.h`
- Purpose: main internal header for DCSS types, low-level register helpers, and submodule APIs.
- Important symbols: MMIO helper macros (`dcss_writel`, `dcss_set`, etc.), `struct dcss_type_data`, `struct dcss_dev`, context-loader enums, and all submodule prototypes.
- Dependencies: DRM format/plane headers, PM, videomode, Linux I/O.
- Integration role: common contract used across the whole DCSS implementation.
- Risks: `struct dcss_dev` owns many opaque submodule pointers; offset fields in `dcss_type_data` must match SoC layout.
- Study notes: `dcss_update()` is a direct read-modify-write helper, unlike the context-loader-based programming used for many runtime paths.
