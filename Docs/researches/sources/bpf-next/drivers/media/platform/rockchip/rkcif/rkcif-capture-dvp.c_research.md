# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.c`
Purpose: implements the Rockchip CIF DVP capture backend: SoC-specific input/output format tables, register maps, DVP stream start/stop/reset/crop, ISR handling, and interface/stream registration. Key symbols are `dvp_out_fmts`, `px30_dvp_in_fmts`, `rk3568_dvp_in_fmts`, the two `rkcif_*_dvp_match_data` descriptors, low-level register helpers (`rkcif_dvp_{read,write,get_addr}`), and the runtime hooks wired into `struct rkcif_stream`.

Dependencies/integration: relies on `rkcif-common.h` data structures, `rkcif-interface.c` format lookup/crop plumbing, `rkcif-stream.c` ping-pong DMA handling, and register bit definitions in `rkcif-regs.h`; `rkcif-dev.c` calls `rkcif_dvp_register()` and dispatches `rkcif_dvp_isr()`. Risks/study notes: format support is table-driven and SoC-dependent, some advertised formats like `RGB888_1X24` lack explicit `dvp_fmt_val`, raw paths force `VIR_LINE_WIDTH = width * 2`, and DVP interrupt handling validates only `lastline` against configured height before resetting capture, so frame-corruption diagnosis hinges on these status registers.
