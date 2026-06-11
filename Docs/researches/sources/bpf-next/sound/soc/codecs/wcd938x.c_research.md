# Research: sources/bpf-next/sound/soc/codecs/wcd938x.c

Source group: `group-004330-3a1ef95af8fb`
Grouped report: `Docs/researches/groups/group-004330-3a1ef95af8fb_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd938x.c`
- **Purpose:** Main ALSA SoC codec/platform driver for Qualcomm `WCD9380`/`WCD9385`. It owns codec power-up sequencing, DAPM widget/event logic, SoundWire port wiring, MBHC headset detection, runtime IRQ setup, DT parsing, and master binding of separate RX/TX SoundWire slave components.
- **Important symbols/configuration:**  
  - `struct wcd938x_priv` is the central state carrier: regmap, slave handles, MBHC/clsh helpers, jack state, GPIO/mux handles, per-micbias refs, TX ADC modes, RX mode, watchdog IRQ ids, and status bits.  
  - Variant split is driven by EFUSE `WCD938X_DIGITAL_EFUSE_REG_0` via `WCD938X_ID_MASK`, selecting `wcd9380_snd_controls` vs `wcd9385_snd_controls`.  
  - DAPM event handlers do most hardware sequencing: `wcd938x_codec_enable_rxclk`, `*_dac_event`, `*_enable_*_pa`, `wcd938x_codec_enable_adc`, `wcd938x_adc_enable_req`, `wcd938x_codec_enable_dmic`, `wcd938x_codec_enable_micbias*`. These are register-write-heavy and encode required hardware delays.  
  - SoundWire mapping is managed through `wcd938x_sdw_connect_port()`, `wcd938x_connect_port()`, `wcd938x_tx_swr_ctrl()`, and the ALSA controls `wcd938x_get/set_swr_port()`.  
  - MBHC support is substantial: `wcd_mbhc_fields[]`, `mbhc_cb`, `wcd938x_mbhc_init()`, moisture detection helpers, micbias coordination, and impedance measurement in `wcd938x_wcd_mbhc_calc_impedance()`.
- **Dependencies:** Linux ASoC/DAPM, `regmap`, SoundWire (`sdw_slave`, per-port configs), component framework, runtime PM, GPIO/mux/regulator APIs, and Qualcomm helper modules from `wcd-clsh-v2.h`, `wcd-common.h`, `wcd-mbhc-v2.h`, plus register definitions from `wcd938x.h`.
- **Integration role:**  
  - Acts as the aggregate codec device above separate RX/TX SoundWire slaves. `wcd938x_bind()` discovers slave devices from DT phandles, links device PM ordering, steals TX regmap as the main CSR interface, initializes IRQ domain/regmap-irq, then registers the ASoC component and DAIs.  
  - Exposes one playback DAI (`wcd938x-sdw-rx`) and one capture DAI (`wcd938x-sdw-tx`), delegating stream setup/free/hw_params to SoundWire helper code in the slave layer.  
  - Implements `.set_jack` so MBHC starts/stops from the machine driver.
- **Risks / tricky areas:**  
  - Many paths rely on exact `usleep_range()` delays and event ordering; regressions here are likely hardware-visible pops, watchdog trips, or missing bias/clock enables.  
  - Shared counters/flags such as `flyback_cur_det_disable`, `status_mask`, `micb_ref[]`, and `pullup_ref[]` coordinate nested power users; imbalance would leave current detection, micbias, or PA timing wrong.  
  - `wcd938x_tx_swr_ctrl()` derives TX SoundWire clock from currently enabled ADC mode bits; mixed-mode capture paths are compressed to a single chosen rate, so understanding the intended precedence matters.  
  - IRQ threading is intentionally minimal (`wcd938x_wd_handle_irq()` just returns `IRQ_HANDLED`), so watchdog IRQs appear to serve mostly as enable/disable-able fault latches rather than active recovery logic in this file.
- **Study notes:** Start from `wcd938x_probe()` → `wcd938x_bind()` → `wcd938x_soc_codec_probe()` for lifecycle, then read `wcd938x_dapm_widgets[]`/`wcd938x_audio_map[]` alongside the event handlers, and finally the MBHC block, which is effectively a second subsystem embedded in the driver.
