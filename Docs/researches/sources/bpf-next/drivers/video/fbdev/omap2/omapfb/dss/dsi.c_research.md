# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dsi.c

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dsi.c`
- Purpose: full OMAP DSI host/controller driver, covering register access, IRQ dispatch, PLL/CIO/protocol setup, virtual channel I/O, command/video mode timing calculation, ULPS handling, runtime PM, and output registration.
- Core state is in `struct dsi_data`: mapped register bases, IRQ info, clocks/regulator, `struct dss_pll pll`, VC ownership/config, locks (`mutex`, `semaphore`, spinlocks), cached timing/clock configs, lane map, LP clock state, manager/video timings, and exported `output`.
- Register/bitfield layer is explicit: `struct dsi_reg`, `DSI_REG(...)`, `dsi_read_reg()`, `dsi_write_reg()`, `REG_GET`, `REG_FLD_MOD`. The file hardcodes protocol, PHY, and PLL register layouts and their interrupt bit definitions.
- IRQ architecture: `omap_dsi_irq_handler()` snapshots global/VC/CIO status, acks hardware, copies ISR tables under lock, then dispatches via `dsi_handle_isrs()` and accumulates errors/stats. Registration is limited by `DSI_MAX_NR_ISRS`, so consumers only get two slots per IRQ domain.
- Clock/timing logic is a major subsystem. `dsi_set_config()` selects `dsi_cm_calc()` or `dsi_vm_calc()`, deriving PLL HSDIV outputs, DISPC divisors, LP clock divisors, and either command-mode minimal timings or video-mode blanking/layout (`dsi_vm_calc_blanking()`).
- PHY/protocol bring-up is layered: `dsi_display_init_dsi()` enables PLL, selects DSI clock source, initializes ComplexIO (`dsi_cio_init()`), programs protocol timings (`dsi_proto_timings()`), LP clock divisor, FIFO/timeouts/protocol flags (`dsi_proto_config()`), then enables all VCs and interface.
- Data transfer path: VC helpers implement short/long packet writes, read requests, BTA synchronization, RX FIFO parsing, TE-assisted updates, and DISPC-fed command/video transfers. `dsi_update()` schedules framedone callbacks and uses manager update APIs rather than pushing pixels directly in software.
- Integration role: `dsi_ops` exposes bus locking, pin config, mode config, VC allocation, command/generic read-write APIs, video-output toggling, TE, and display enable/disable to downstream panel drivers and DSS core.
- Risks: many waits are polling/time-based (`wait_for_bit_change`, completion timeouts, 250 ms framedone/TE watchdogs); several paths use `BUG()`/`WARN_ON()` for unexpected conditions; ULPS exit/entry and lane override are fragile hardware workarounds; throughput/timing calculations depend on exact SoC features and lane count.
- Study notes: read this file in layers: IRQ/VC plumbing first, then PLL/CIO/protocol init, then `dsi_set_config()` clock math, then update/read-write paths. The command vs video mode split is the main conceptual boundary.
