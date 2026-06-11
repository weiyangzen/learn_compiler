# Research: sources/bpf-next/drivers/iio/adc/meson_saradc.c

Source group: `group-001932-b7232659a93f`
Grouped report: `Docs/researches/groups/group-001932-b7232659a93f_research.md`

## `sources/bpf-next/drivers/iio/adc/meson_saradc.c`
- Purpose: platform IIO driver for Amlogic Meson SAR ADC blocks across multiple SoC generations, handling clocks, regulators, optional BL30 firmware arbitration, calibration, internal mux channels, and optional temperature sensor support.
- Important symbols/config: `struct meson_sar_adc_param` captures SoC-specific register model, resolution, clock rate, temperature conversion constants, and hardware quirks; `struct meson_sar_adc_priv` keeps regmaps/clocks/completion/calibration/temp-trim state and current CH7 mux; `meson_sar_adc_get_sample()` is the main synchronized sample path.
- Dependencies: MMIO regmap, IRQ/completion, regulator `vref`, several clocks (`clkin`, `core`, optional `adc_clk`/`adc_sel` or internally registered divider/gate clocks), nvmem cell `temperature_calib`, optional syscon `amlogic,hhi-sysctrl`, firmware-compatible match data.
- Integration role: `probe()` selects SoC params from OF match, maps registers, requests IRQ, resolves clocks and regulator, optionally loads temperature calibration, chooses channel table with or without temp sensor, initializes hardware, enables the ADC, performs CH7-based calibration (`calibscale`/`calibbias`), and registers the IIO device; suspend/resume disable/reenable hardware.
- Risks: behavior is heavily SoC-specific and partly reverse-engineered (`undocumented`, `workaround`, BL30 coordination); calibration depends on internal CH7 mux voltage ladders; BL30 shared-access logic can fail/timeout; many register writes encode undocumented requirements.
- Study notes: start with `meson_sar_adc_param` variants, then `meson_sar_adc_init()`, `meson_sar_adc_hw_enable()`, and `meson_sar_adc_calib()`. This file is more of a hardware bring-up driver than a simple ADC readout wrapper.
