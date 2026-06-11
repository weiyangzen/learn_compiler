## `sources/bpf-next/sound/soc/codecs/wm8962.c`
Purpose: A Linux ASoC codec driver for the Wolfson WM8962 over I2C. It owns register defaults/caching, clock/FLL programming, ALSA mixer controls, DAPM graph construction, jack/beep/GPIO side features, IRQ handling, and runtime PM for the codec power domain.

Important symbols and configuration:
- `struct wm8962_priv`: central per-device state. Tracks `regmap`, `component`, SYSCLK/FLL state, DSP2 enable bits, mic/beep work items, bulk regulators, optional GPIO chip, IRQ polarity/runtime state, and TDM/master settings.
- `wm8962_reg[]`: very large regmap default table, including normal audio registers plus DSP/EQ/retune coefficient RAM regions. This is the cache baseline and effectively documents the codec’s software-visible register map.
- `wm8962_volatile_register()` / `wm8962_readable_register()`: regmap policy gates. The readable switch is exhaustive and high-maintenance; missing entries would silently break cache or userspace access.
- Mixer/control metadata:
  - TLV scales like `inpga_tlv`, `digital_tlv`, `eq_tlv`.
  - ALSA controls in `wm8962_snd_controls[]`, plus mono/stereo speaker variants.
  - DSP2 helper controls via `WM8962_DSP2_ENABLE(...)`, byte controls for EQ/3D/DRC/VSS/HDBass coefficients.
- DAPM topology:
  - Widgets in `wm8962_dapm_widgets[]` and speaker-mode variants.
  - Routes in `wm8962_intercon[]` and mono/stereo speaker route tables.
  - Event hooks `tp_event`, `cp_event`, `hp_event`, `out_pga_event`, `dsp2_event` implement hardware sequencing, thermal sensing enables, charge-pump delay, DC-servo startup, and DSP start/stop.
- Clocking/data-path configuration:
  - `wm8962_configure_bclk()` derives BCLK/LRCLK divisors from SYSCLK and current stream params.
  - `wm8962_hw_params()`, `wm8962_set_dai_fmt()`, `wm8962_set_dai_sysclk()`, `wm8962_set_tdm_slot()` program audio interface width/rate/mastering.
  - `fll_factors()` and `wm8962_set_fll()` compute/program fractional FLL divisors and optionally wait for IRQ-backed lock completion.
- Bus/device integration:
  - `wm8962_i2c_probe()` powers supplies, verifies chip ID (`0x6243`), applies pdata/DT config, initializes IRQs/PM/regcache, and registers the ASoC component/DAI.
  - `wm8962_set_pdata_from_of()` recognizes DT properties `spk-mono`, `mic-cfg`, `gpio-cfg`, plus optional `mclk`.
  - Runtime PM handlers re-enable MCLK/regulators, reset/resync regcache, reapply biasing, and tear everything down on suspend.

Dependencies:
- Heavy use of ASoC core APIs: `snd_soc_component_*`, DAI ops, DAPM widgets/routes/events, jack reporting, TLV helpers.
- Linux infrastructure: `regmap`, `regulator_bulk_*`, `pm_runtime`, `clk`, threaded IRQs, workqueues/completions/mutexes, optional `gpiolib`, optional input subsystem for beep injection.
- Register names/bitfields come from local `"wm8962.h"` and public `<sound/wm8962.h>`.

Integration role:
- Exposes codec controls and signal routing to machine drivers through one DAI named `"wm8962"`, supporting 1-2 channels, 8 kHz to 96 kHz, and 16/20/24/32-bit PCM.
- Bridges board description into codec behavior through platform data / DT, especially speaker mono mode, mic detect thresholds, GPIO init, DC measurement mode, MCLK, and IRQ polarity.
- Handles optional non-audio integration points directly in the codec driver: headset mic detect IRQs, thermal fault reporting, sysfs/input-driven beep, and GPIO export.

Risks and sharp edges:
- The readable-register switch and giant default table are fragile to register-map drift; omissions or wrong volatility can create hard-to-debug cache incoherency.
- Several sequences depend on tight power/clock ordering: `wm8962_configure_bclk()` temporarily forces SYSCLK on; `hp_event()` waits for DC-servo completion; runtime resume resets and immediately resyncs cache. Changes here can regress pop/click behavior or fail on slow hardware.
- `wm8962_dsp2_ena_put()` reads DSP running state before taking `dsp2_ena_lock`, so enable/disable logic is only partially serialized.
- `wm8962_set_fll()` mixes runtime PM, IRQ-based lock waiting, and multiple hardware clock sources; timeout or missing IRQ support can leave clocks disabled or FLL state stale.
- Beep and mic detection are asynchronous workqueue paths that touch DAPM/component state; they rely on the component remaining valid and powered correctly.
- GPIO support is sparse and non-linear (`2,3,5,6` only), with special handling for missing register 515; callers cannot assume normal gpiochip semantics.

Study notes:
- Best entry points for understanding lifecycle are `wm8962_i2c_probe()`, `wm8962_probe()`, `wm8962_runtime_resume()`, and `wm8962_runtime_suspend()`.
- For audio routing, read controls/widgets/routes together; the codec exposes both direct DAC paths and bypass/mixer paths for headphone and speaker outputs.
- For clocking, trace `hw_params` -> `configure_bclk` and `set_sysclk`/`set_fll`; the driver separates source selection, stream-derived BCLK calculation, and hardware divisor programming.
- For board bring-up, DT/platform-data handling plus the early GPIO/micbias/speaker-mono programming in `wm8962_i2c_probe()` are the most board-specific pieces.
