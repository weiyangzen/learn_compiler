# Research: sources/bpf-next/drivers/iio/adc/ti-ads131e08.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads131e08.c`
- Purpose: SPI IIO driver for ADS131E04/E06/E08 multi-channel ADCs, with per-channel DT-configured gain/mux, direct reads, and triggered buffered capture.
- Important symbols/config: `ads131e08_state` tracks dynamic channel configuration, data-rate-dependent frame sizing, completion/trigger state, and temporary RX/TX buffers; `ads131e08_data_rate_tbl[]` and `ads131e08_pga_gain_tbl[]` encode valid user-visible settings.
- Data/control flow: `ads131e08_alloc_channels()` builds `iio_chan_spec` entries from child fwnodes (`reg`, optional `ti,gain`, optional `ti,mux`); `ads131e08_initial_config()` resets, disables continuous-read default, programs data rate/reference/channel setup, powers down unused channels, and forces one offset calibration cycle before normal use.
- Dependencies/integration: depends on SPI, optional external `vref` regulator or internal reference selection via `ti,vref-internal`, mandatory `adc-clk`, mandatory DRDY IRQ, and IIO triggered-buffer/trigger frameworks.
- Risks: direct reads and triggered reads share the same `START`/DRDY/completion path, so timing relies on IRQ correctness; 16-bit samples at high rates are packed into the fixed 24-bit scan format with a manual sign-extension tweak in the trigger handler; `channel->address` indexes `channel_config`, while `channel->channel` maps hardware channel number, so code relies on that distinction staying consistent.
- Study notes: useful reference for DT-described sparse channel subsets and for handling variable sample widths while keeping a stable IIO scan type.
