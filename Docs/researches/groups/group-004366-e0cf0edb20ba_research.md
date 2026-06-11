## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-reg.h`
- Purpose: SoC register map and bitfield catalog for the MT8183 audio front end. It defines MMIO offsets, terminal `AFE_MAX_REGISTER`, IRQ status width, and per-register shift/mask helpers consumed by driver code.
- Important symbols: large address block for memifs (`AFE_DL*`, `AFE_VUL*`, `AFE_AWB*`), transport blocks (`AFE_I2S_CON*`, `PCM*_INTF_CON*`, `AFE_TDM_CON*`, `AFE_HDMI_*`), clock/IRQ control (`AFE_HD_ENGEN_ENABLE`, `AFE_IRQ_MCU_*`), and analog/ADDA controls (`AFE_ADDA_*`, sidetone, sinegen).
- Integration role: this is the hardware ABI for register programming; all regmap writes in MT818x AFE drivers depend on these offsets and bit encodings being exact.
- Risks: many generic macro names are reused across different register sections (`INV_LRCK_SFT`, `I2S_ONOFF_NOT_RESET_CK_ENABLE_SFT`, etc.), so call sites must rely on context rather than unique names; any mismatch between offsets and silicon/manual becomes a silent hardware-control bug.
- Study notes: the header is organized by functional block, so tracing playback/capture paths is easiest by grouping memif control, interface control, IRQ, and clock-engine registers rather than reading linearly.

## `sources/bpf-next/sound/soc/mediatek/mt8186/Makefile`
- Purpose: Kbuild manifest for the MT8186 ASoC driver objects.
- Important symbols/config: `snd-soc-mt8186-afe-y` aggregates the platform core, clock, GPIO, DAI, control, and codec-common objects into `snd-soc-mt8186-afe.o`; `CONFIG_SND_SOC_MT8186_MT6366` separately builds `mt8186-mt6366.o`.
- Dependencies: tied to Kconfig symbols `CONFIG_SND_SOC_MT8186` and `CONFIG_SND_SOC_MT8186_MT6366`.
- Integration role: defines the compilation boundary for the MT8186 machine-independent audio platform driver.
- Risks/study notes: object order matters for readability more than linkage here, but it also shows subsystem decomposition: PCM core, audsys clock layer, pinctrl, then per-DAI feature blocks.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-clk.c`
- Purpose: runtime clock orchestration for the MT8186 AFE: top-level enable/disable, APLL selection, master-clock setup, and clock handle discovery.
- Important symbols: `aud_clks[]` maps `CLK_*` enum values to clock names; `mt8186_afe_enable_clock()` powers core audio clocks; `mt8186_apll1_enable()/apll2_enable()` program tuner regs and high-definition engine bits; `mck_div[]` maps logical MCK outputs to mux/divider clocks.
- Dependencies: Linux CCF (`clk_prepare_enable`, `clk_set_parent`, `clk_set_rate`), regmap for `AFE_APLL*_TUNER_CFG` and `AFE_HD_ENGEN_ENABLE`, syscon phandles from DT, and `struct mt8186_afe_private`.
- Integration role: this file is the bridge between DAI/sample-rate demands and the SoC clock tree. PCM/DAI code calls into it indirectly via runtime PM and per-interface MCK setup.
- Risks: `mt8186_apll1_enable()` and `mt8186_apll2_enable()` ignore the return value of `apll*_mux_setting()`, so later steps can run on a failed mux transition; `mt8186_mck_enable()` does not unwind partially enabled clocks on parent/rate failure; `mt8186_init_clock()` tolerates missing `devm_clk_get()` results by storing `NULL`, which pushes errors to later runtime paths.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-clk.h`
- Purpose: public clock-control interface and clock ID namespace for the MT8186 audio driver.
- Important symbols: APLL names (`APLL1_W_NAME`, `APLL2_W_NAME`), `MT8186_APLL1/2`, full `CLK_*` enum ending at `CLK_NUM`, and the exported control APIs for core clocks, APLLs, and MCKs.
- Dependencies: consumed by the PCM core and individual DAI blocks; relies on the same enum ordering as `aud_clks[]` in the C file.
- Integration role: defines the stable intra-driver contract for clock operations.
- Risks/study notes: the `CLK_*` enum is order-coupled to both the `aud_clks[]` string table and private `clk[]` storage; changing enum order without updating those arrays breaks lookup silently.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-common.h`
- Purpose: shared MT8186 driver taxonomy and per-device private state.
- Important symbols: memif IDs, DAI IDs, IRQ IDs, MTKAIF protocol enums, default memif aliases (`PRIMARY`, `RECORD`, `MMAP_*`, etc.), MCK IDs, and `struct mt8186_afe_private`.
- Dependencies: includes `mt8186-reg.h` and the common AFE base framework. The private struct holds clock arrays, syscon regmaps, DAI private pointers, IRQ counters, xrun state, MTKAIF calibration data, and MCK rates.
- Integration role: this is the central index layer shared across PCM, GPIO, clock, and DAI files; most arrays and switch statements use these IDs.
- Risks: table-driven code elsewhere assumes these enum values stay aligned with memif/IRQ metadata arrays; the private struct contains several typo-prone fields (`mtkaif_looback*`) and many loosely typed integers, so misuse is easy.
- Study notes: understanding this header first makes the rest of the MT8186 files much easier, because nearly every cross-file switch and array index comes from here.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-control.c`
- Purpose: helper layer for sample-rate encoding and generic DAI-private allocation.
- Important symbols: `mt8186_general_rate_transform()`, `mt8186_rate_transform()`, `mt8186_tdm_relatch_rate_transform()`, plus private local mappings for general, PCM, and TDM rate enums.
- Dependencies: rate transforms are consumed by memif/IRQ/DAI programming paths; `mt8186_dai_set_priv()` uses managed allocation tied to the device.
- Integration role: converts ALSA rates into hardware register codes, selecting specialized mappings for PCM and TDM blocks while defaulting everything else to the general table.
- Risks: invalid rates only log and fall back to 48 kHz codes, which avoids hard failure but can mask caller bugs; `mt8186_dai_set_priv()` trusts `id` and `priv_size` with no bounds validation.
- Study notes: the file is small but critical because many later register writes assume these encoded rate values are correct.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-gpio.c`
- Purpose: pinctrl-based pad-state management for audio interfaces.
- Important symbols: `enum mt8186_afe_gpio`, `aud_gpios[]` naming the DT pinctrl states, `mt8186_afe_gpio_init()`, and `mt8186_afe_gpio_request()` dispatching by DAI/uplink direction.
- Dependencies: Linux pinctrl consumer API, DAI IDs from `mt8186-afe-common.h`, and serialized access through `gpio_request_mutex`.
- Integration role: DAPM event handlers in DAI code call this to switch MOSI/MISO, I2S, TDM, and PCM pins on demand.
- Risks: `aud_pinctrl` and `aud_gpios[]` are file-global, so the implementation assumes a single relevant device instance; missing pin states are only debug-logged during init, which keeps boot tolerant but can defer failures until path activation.
- Study notes: ADDA is special-cased into separate UL/DL helpers because its clock/data pins are split by direction; all other DAIs map directly to ON/OFF pinctrl states.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-gpio.h`
- Purpose: small public header for the GPIO/pinctrl control layer.
- Important symbols: `mt8186_afe_gpio_init()` and `mt8186_afe_gpio_request()`.
- Dependencies: called by probe-time setup and DAPM event code.
- Integration role: exposes pin state management without leaking the internal enum or pinctrl details.
- Risks/study notes: the banner comment says `mt6833-afe-gpio.h`, which is likely copied text and a small maintenance smell rather than a functional issue.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-pcm.c`
- Purpose: main MT8186 AFE platform driver: memif FE DAIs, regmap setup, IRQ handling, runtime PM, DAPM wiring for memifs/channel-merge, and platform probe.
- Important symbols/config: `mt8186_afe_hardware`; FE ops (`startup`, `hw_params`, `prepare`, `trigger`); huge `memif_data[]` and `irq_data[]` tables that bind logical memifs/IRQs to concrete registers and bitfields; `mt8186_afe_regmap_config`; `mt8186_afe_pcm_dev_probe()`.
- Dependencies: common MediaTek AFE framework (`mtk-afe-platform-driver.h`, `mtk-afe-fe-dai.h`), regmap, runtime PM, reset control, reserved memory, platform IRQs, and many register/interconnect macros from visible headers.
- Integration role: this is the driver spine. It instantiates the device, binds all sub-DAIs, owns regmap/runtime state, exposes ALSA component registration, and translates stream lifecycle events into memif/IRQ programming.
- Risks: `mt8186_afe_irq_handler()` returns a negative `ret` in one error path despite `irqreturn_t`; runtime resume does not unwind clocks if `mt8186_afe_enable_cgs()` fails; the comment says dynamic IRQ allocation but all visible memifs are preassigned `const_irq = 1`; the volatility list is long and hand-maintained, so omissions can create stale regcache behavior.
- Study notes: this file is easiest to read in layers: FE stream ops, user kcontrols, DAPM topology, memif metadata tables, regmap policy, IRQ handler, runtime PM, then probe/registration.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-audsys-clk.c`
- Purpose: registers local gate clocks for the audio subsystem against AFE MMIO registers so later code can obtain them through the common clock framework.
- Important symbols: `struct afe_gate`, `GATE_AUD*` macros, `aud_clks[]` describing gate bit positions in `AUDIO_TOP_CON0/1/2`, `mt8186_audsys_clk_register()`, and the managed unregister callback.
- Dependencies: Linux clk provider/clkdev APIs, AFE base address MMIO, `mt8186-audsys-clkid.h` IDs, and `struct mt8186_afe_private::lookup`.
- Integration role: creates named clocks such as `aud_dac_clk`, `aud_i2s*_bclk`, and hi-res/audio-engine gates so the rest of the driver can use `devm_clk_get()` uniformly.
- Risks: clock registration failures are logged and skipped, which can leave later runtime code with missing clocks; if `kzalloc_obj(*cl)` fails after some clocks were registered, the function returns before installing the managed cleanup action, so partial registrations rely on probe teardown behavior rather than explicit unwind.
- Study notes: this layer models audio-local gate bits as CCF clocks instead of open-coded regmap toggles, which is why DAPM clock supplies in DAI files can refer to names like `aud_dac_clk`.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-audsys-clk.h`
- Purpose: public declaration for audsys gate-clock registration.
- Important symbols: `mt8186_audsys_clk_register(struct mtk_base_afe *afe)`.
- Dependencies/integration: used from `mt8186_init_clock()` before bulk `devm_clk_get()` acquisition.
- Risks/study notes: intentionally minimal; the real contract is semantic, not structural, because the registered clock names must match the string table in `mt8186-afe-clk.c`.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-audsys-clkid.h`
- Purpose: ID enum for locally registered audsys gate clocks.
- Important symbols: `CLK_AUD_*` values ending at `CLK_AUD_NR_CLK`.
- Dependencies: indexes `aud_clks[]` and `lookup[]` in `mt8186-audsys-clk.c`.
- Integration role: provides compile-time ordering for gate registration/unregistration bookkeeping.
- Risks/study notes: this enum is purely positional, so reorderings are dangerous unless every indexed table changes with it.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-adda.c`
- Purpose: ADDA and AP DMIC DAI implementation: playback/capture widgets, MTKAIF/AP-DMIC selection, GPIO/pad events, and ADDA register programming during `hw_params`.
- Important symbols: `struct mtk_afe_adda_priv` for cached UL/DL rates; DAPM supplies like `ADDA Enable`, `ADDA Playback Enable`, `ADDA Capture Enable`, `AUD_PAD_TOP`, `ADDA_MTKAIF_CFG`; `MTKAIF_DMIC Switch`; `mtk_dai_adda_hw_params()`.
- Dependencies: regmap, GPIO layer, ADDA-common helper transforms from `mtk-dai-adda-common.h`, interconnection register IDs, clock-supply widgets, and MTKAIF calibration state stored in `mt8186_afe_private`.
- Integration role: owns the analog codec-side AFE path. It ties memif/interconnection mixers to ADDA playback/capture endpoints and handles protocol-specific MTKAIF timing setup.
- Risks: `get_adda_priv_by_name()` depends on widget name prefixes, so renaming widgets can break rate-based conditional clock routing; GPIO request return values are ignored in event paths; the comment says “hires source from apll1” while the route actually binds `top_mux_audio_h` to `APLL2_W_NAME`, so either comment or routing intent is inconsistent.
- Study notes: the file shares one private state block between `ADDA` and `AP_DMIC`, so capture-side rate and mode behavior is intentionally coupled.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-hostless.c`
- Purpose: defines hostless DAIs and pure-routing DAPM topology for internal loopback/FM/src/AAudio style paths that do not terminate at a normal CPU PCM memif.
- Important symbols: `mt8186_hostless_hardware`, `mtk_dai_hostless_routes[]`, `mtk_dai_hostless_startup()`, and the `mtk_dai_hostless_driver[]` array covering LPBK, FM, SRC, barge-in, UL-only, and AAudio paths.
- Dependencies: ALSA SoC core plus widgets/routes declared in other DAI files (`ADDA_DL_CH*`, `Connsys I2S`, `HW Gain`, `HW_SRC_*`, `I2S*`).
- Integration role: these DAIs expose internal audio pipelines as routable endpoints so userspace or machine topology can activate DSP-less paths entirely inside the AFE fabric.
- Risks: there is no extra trigger/hw_params logic beyond generic startup constraints, so correctness depends heavily on the surrounding DAPM graph and other DAI blocks being configured first; debugging hostless failures will mostly be route/power-state debugging, not stream-lifecycle debugging.
- Study notes: this file is almost entirely topology. The most useful reading strategy is to follow each named path family end-to-end: loopback, FM, SRC_1, SRC_Bargein, and AAudio.
