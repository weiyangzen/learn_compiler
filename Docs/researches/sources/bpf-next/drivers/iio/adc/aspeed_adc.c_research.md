# Research: sources/bpf-next/drivers/iio/adc/aspeed_adc.c

Source group: `group-001929-ad60d43b428c`
Grouped report: `Docs/researches/groups/group-001929-ad60d43b428c_research.md`

## `sources/bpf-next/drivers/iio/adc/aspeed_adc.c`
- Purpose: platform IIO driver for Aspeed AST2400/2500/2600/2700 ADC blocks, covering clock-tree setup, trim loading, compensation, optional battery-sensing mode, and direct raw/scale/sample-rate access.
- Important symbols: `struct aspeed_adc_model_data` describes SoC differences such as rate limits, fixed/internal Vref behavior, trim-source location, prescaler need, battery-sense support, and channel count; `struct aspeed_adc_data` stores runtime clock handles, current Vref, compensation value, sample period, and battery-sense gain.
- Configuration: probe builds an internal clock chain (`fixed_div` -> optional prescaler -> scaler), deasserts reset, configures Vref from regulator or `aspeed,int-vref-microvolt`, optionally enables `aspeed,battery-sensing`, loads trim data from the SCU/syscon, and starts the ADC in normal mode.
- Integration role: IIO callbacks expose raw sample reads from memory-mapped per-channel registers, global scale derived from Vref and 10-bit resolution, sample-frequency control via the scaler clock, and offset derived from the compensation routine; channel tables differ when battery sensing repurposes the last channel.
- Dependencies: MMIO, clk framework including dynamically registered divider clocks, reset control, syscon/regmap for OTP trim, optional regulators, IIO direct mode, and `readl_poll_timeout` for init-ready parts.
- Risks/study notes: compensation is derived from repeated reads of channel 0 forced to half-reference and then applied as a software offset to all channels; battery-sense support is intentionally special-cased to the last channel and temporarily rewrites engine-control bits around reads, so mixed normal/battery usage is sensitive to control-register restoration.
