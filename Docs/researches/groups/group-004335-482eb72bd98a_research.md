## `sources/bpf-next/sound/soc/codecs/wm5102.c`
- Purpose: ASoC codec driver for WM5102, wiring the Arizona core into ALSA controls, DAPM power/routing, DAIs, FLL setup, compressed DSP offload, and platform probe/remove.
- Important symbols/configuration: `struct wm5102_priv` embeds `arizona_priv` plus two `arizona_fll`s; `wm5102_dsp1_regions` defines ADSP1 memory windows; `wm5102_sysclk_reva_patch`/`_revb_patch` are revision-specific register patches applied from `wm5102_sysclk_ev()`; `wm5102_adsp_power_ev()` coordinates DVFS and DSP clock selection; `wm5102_out_comp_*` implements custom output-compensation controls guarded by `arizona->dac_comp_lock`.
- Dependencies: Heavy reuse of Arizona helpers/macros from `arizona.h`, `linux/mfd/arizona/*`, and `wm_adsp.h`: `arizona_clk_ev`, `arizona_dvfs_*`, `arizona_init_*`, `arizona_set_fll`, `wm_adsp2_*`, `ARIZONA_MIXER_*`, `WM_ADSP2`, etc. Register access is through `regmap`.
- Integration role: Exposes a large control surface (`wm5102_snd_controls`), DAPM widget graph/routes, 8/2/2-channel AIF DAIs plus three Slimbus DAIs and trace DAIs, and registers compressed-stream callbacks through `wm5102_compress_ops`. Probe initializes ADSP1, jack support, FLLs, fixed secondary sample rates, volume-update latch bits, runtime PM, DSP IRQ, speaker IRQs, and component registration.
- Risks and study notes: The revision patch tables are opaque hardware workarounds with no semantic annotation; correctness depends on event ordering in `wm5102_sysclk_ev()`. Most routing/control behavior is macro-generated, so debugging usually requires expanding `ARIZONA_*`/`WM_ADSP*` helper definitions. Compressed-stream support is only bound to `adsp[0]`, and the IRQ path treats `-ENODEV` as spurious.

## `sources/bpf-next/sound/soc/codecs/wm5102.h`
- Purpose: Minimal public header for WM5102 codec-specific constants.
- Important symbols/configuration: Defines FLL selector IDs `WM5102_FLL1`, `WM5102_FLL2`, `WM5102_FLL1_REFCLK`, and `WM5102_FLL2_REFCLK`.
- Dependencies: Includes `arizona.h`; the constants are consumed by `wm5102_set_fll()` in the C file.
- Integration role: Provides the ABI between machine drivers/core ASoC code and the codec driver for PLL/FLL selection.
- Risks and study notes: Very small surface area; the main thing to verify is that external callers use these IDs consistently with the `switch` in `wm5102_set_fll()`.

## `sources/bpf-next/sound/soc/codecs/wm5110.c`
- Purpose: A richer Arizona-family codec driver for WM5110 with four ADSPs, ANC/RXANC paths, voice-trigger plumbing, multiple digital interfaces, and revision-specific analog/headphone workarounds.
- Important symbols/configuration: `WM5110_NUM_ADSP` drives multi-DSP setup; `wm5110_dsp{1..4}_regions` plus `wm5110_dsp_regions[]` define DSP memory maps; `wm5110_sysclk_revd_patch`/`_reve_patch` are SYSCLK workaround sequences; `wm5110_hp_pre_enable()`/`_pre_disable()` and `wm5110_put_dre()` handle DRE-sensitive headphone sequencing; `wm5110_in_analog_ev()` batches analog-input enable sequencing for older revisions; `wm5110_open()` maps compressed streams to ADSP indices by DAI name.
- Dependencies: Same Arizona/WM ADSP stack as WM5102, plus ANC-related helpers such as `arizona_anc_ev`, voice-trigger notifier support via `arizona_call_notifiers`, and dense use of `ARIZONA_*` widget/route macros.
- Integration role: Registers a very large control/DAPM topology including RXANC input/output muxes, four DSPs, AIF/Slimbus paths, voice-control trace paths, and DRE/NG/ASRC/ISRC controls. Probe creates all four ADSP descriptors, initializes FLLs with `vco_mult = 3`, sets fixed SR2/SR3 rates, enables IRQ-driven compressed offload/voice trigger, and registers the component/DAIs.
- Risks and study notes: Several critical behaviors are revision-gated (`rev 0...4`, `rev 3`, default newer silicon), so bugs can be silicon-specific. `wm5110_open()` uses string comparison on codec DAI names to choose the ADSP, which is functional but brittle. Input PGA access is DAPM-mutex serialized because the same registers participate in power sequencing, so race analysis matters here.

## `sources/bpf-next/sound/soc/codecs/wm5110.h`
- Purpose: Minimal WM5110-specific header for FLL selector constants.
- Important symbols/configuration: Defines `WM5110_FLL1`, `WM5110_FLL2`, `WM5110_FLL1_REFCLK`, and `WM5110_FLL2_REFCLK`.
- Dependencies: Includes `arizona.h`; consumed by `wm5110_set_fll()`.
- Integration role: Small machine-driver-facing constant interface for PLL/FLL selection.
- Risks and study notes: No logic here; correctness is tied to external use matching the `wm5110_set_fll()` switch cases.

## `sources/bpf-next/sound/soc/codecs/wm8350.c`
- Purpose: Older WM8350 codec driver implementing ALSA controls, DAPM graph, anti-pop output ramping, FLL/clocking control, bias sequencing, and headset/mic jack detection.
- Important symbols/configuration: `struct wm8350_output` tracks shadowed output volume/ramp state; `wm8350_out{1,2}_ramp_step()` and `wm8350_pga_work()` perform gradual PGA ramping on power transitions; `wm8350_put_volsw_2r_vu()` caches OUT1/OUT2 volumes when inactive and forces VU updates; `wm8350_set_dai_*`, `wm8350_pcm_hw_params()`, and `wm8350_set_fll()` implement interface clocking and PLL programming; `wm8350_set_bias_level()` encodes detailed VMID/VREF/anti-pop sequencing from platform data; `wm8350_hp_jack_detect()` and `wm8350_mic_jack_detect()` are exported jack APIs.
- Dependencies: Uses WM8350 MFD/audio headers (`linux/mfd/wm8350/audio.h`, `core.h`), regulator bulk APIs, platform data from `wm8350->codec.platform_data`, and direct register helpers like `wm8350_reg_read/write`, `wm8350_set_bits`, `wm8350_register_irq`.
- Integration role: Registers one full-duplex DAI (`wm8350-hifi`), the full mixer/routing model, component bias callbacks, and IRQ-backed jack reporting. Component probe allocates per-codec state, acquires analog supplies, initializes delayed works, applies bring-up register programming, shadows output volumes, and installs four IRQ handlers.
- Risks and study notes: This driver has a lot of hand-rolled state outside regmap cache: shadow output volumes, ramp state, jack delayed work, and FLL cached frequencies. Bias sequencing and anti-pop timing are heavily platform-data-dependent. There are opaque “magic” writes (`WM8350_SECURITY`, register `0xde`) and a mix of synchronous sleeps/timeouts that deserve scrutiny in suspend/resume or error paths.

## `sources/bpf-next/sound/soc/codecs/wm8350.h`
- Purpose: Small public header for WM8350 codec-specific jack-detect API.
- Important symbols/configuration: Defines `enum wm8350_jack` (`WM8350_JDL`, `WM8350_JDR`) and declares `wm8350_hp_jack_detect()` / `wm8350_mic_jack_detect()`.
- Dependencies: Includes `sound/soc.h` and `linux/mfd/wm8350/audio.h`; implemented by `wm8350.c`.
- Integration role: Exported interface used by board/machine code to attach ALSA jack objects to WM8350 hardware detection.
- Risks and study notes: The file comment says “WM8903 audio codec interface”, which looks like a stale copy/paste artifact; the declarations themselves match WM8350 usage in the C file.

## `sources/bpf-next/sound/soc/codecs/wm8400.c`
- Purpose: WM8400 codec driver handling power regulators, controls, DAPM routing, clock/FLL configuration, audio interface format, and bias/anti-pop management.
- Important symbols/configuration: `struct wm8400_priv` stores the device pointer plus cached sysclk/FLL state; `wm8400_outpga_put_volsw_vu()` is the common “write then set VU bit” helper; `outmixer_event()` blocks conflicting speaker/output mixer selections; `fll_factors()` and `wm8400_set_dai_pll()` compute/program fractional FLL settings; `wm8400_set_bias_level()` manages regulator enable, VREF/VMID, anti-pop, and output discharge sequencing.
- Dependencies: Uses WM8400 MFD/private headers, regulator bulk APIs, and direct component register reads/writes rather than a large shared helper layer. The large control and route tables depend on many `WM8400_*` register/bit definitions from the codec headers.
- Integration role: Exposes one `wm8400-hifi` DAI, large analog mixer topology, and component bias callbacks. Probe acquires regulators, resets the codec reg cache, enables the codec, latches some input VU behavior, and sets default output volumes before component registration is used by ASoC.
- Risks and study notes: The static global `power[]` regulator array is reused across instances, which is simple but non-local state. The driver is register-centric and lightly abstracted, so tracing route behavior means following raw mixer register bits. Some naming is inconsistent (`AILNMUX`/`AIRNMUX`), and there are route-time exclusivity checks in `outmixer_event()` that are easy to miss when changing mixer definitions.

## `sources/bpf-next/sound/soc/codecs/wm8400.h`
- Purpose: WM8400 codec header for clock-divider IDs and divider bitfield constants.
- Important symbols/configuration: Defines divider selector IDs (`WM8400_MCLK_DIV`, `WM8400_DACCLK_DIV`, `WM8400_ADCCLK_DIV`, `WM8400_BCLK_DIV`) and the corresponding register field values for MCLK, DAC/ADC clocks, and BCLK divisors.
- Dependencies: Consumed by `wm8400_set_dai_clkdiv()` and likely by machine drivers configuring the codec DAI.
- Integration role: Small configuration ABI for clock programming from outside the codec core.
- Risks and study notes: This file is purely constants; the key thing to study is how these values map into `wm8400_set_dai_clkdiv()` register masks and whether callers pair them with a compatible `sysclk`/PLL setup.
