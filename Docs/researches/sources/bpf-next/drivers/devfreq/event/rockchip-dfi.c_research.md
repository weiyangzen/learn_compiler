# Research: sources/bpf-next/drivers/devfreq/event/rockchip-dfi.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/event/rockchip-dfi.c`
- Rockchip DFI backend: serves both as a `devfreq-event` provider for DDR load and, under `CONFIG_PERF_EVENTS`, as a custom PMU exporting per-channel DDR read/write/byte/cycle counters through perf.
- Important symbols: `rockchip_dfi_enable()/disable()` manage shared hardware usecount and clocking; `rockchip_dfi_get_event()` computes deltas from `last_event_count` and reports the busiest channel; SoC init hooks (`rk3399_dfi_init`, `rk3568_dfi_init`, `rk3588_dfi_init`) derive DDR type, channel mask, bus width, stride, LPDDR5 mode, and multiplier from PMU GRF registers.
- Integration/risk notes: one logical `devfreq_event_dev` collapses multi-channel data to the busiest channel, while perf exposes richer totals; LPDDR5 DDRMON versions `>= 0x40` are explicitly unsupported; perf-side concurrency is handled with `seqlock_t` and hrtimer sampling, so count rollover and active-event lifetime deserve attention.
