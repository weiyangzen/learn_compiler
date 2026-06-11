# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dev.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dev.c`
- Purpose: DCSS device lifecycle and submodule orchestration.
- Important symbols: clock enable/disable helpers, `dcss_disable_dtg_and_ss()`, `dcss_enable_dtg_and_ss()`, `dcss_submodules_init()`, `dcss_dev_create()`, `dcss_dev_destroy()`, PM callbacks.
- Dependencies: clocks, OF graph, PM runtime, DRM mode-config suspend/resume, all DCSS submodule init/exit APIs.
- Integration role: constructs the `dcss_dev`, initializes MMIO subblocks at fixed offsets, manages clock domains, and coordinates suspend/resume with the DRM side.
- Risks: submodule init ordering is strict; failure unwind is manual; runtime/system suspend both depend on CTXLD draining successfully before clocks are cut.
- Study notes: `disable_callback` is a function pointer used to defer DTG/SS shutoff until CTXLD/IRQ flow confirms safe completion.
