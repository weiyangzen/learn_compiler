## `sources/bpf-next/sound/soc/stm/stm32_sai.h`
Purpose: shared register/bitfield header for the STM32 SAI ASoC driver family. It defines the MMIO layout, protocol/control bit encodings, hardware version markers, and the core per-instance data structures consumed by the parent SAI driver and sub-block driver.

Important symbols/configuration: `STM_SAI_*_REGX` offsets model the per-subblock register bank; `SAI_XCR1_*`, `SAI_XCR2_*`, `SAI_XFRCR_*`, `SAI_XSLOTR_*`, and IRQ/status masks encode the CR1/CR2/frame/slot/interrupt programming model. `STM_SAI_STM32F4` vs `STM_SAI_STM32H7` gates version-specific behavior such as `MCKDIV` width. `STM_SAI_HAS_SPDIF_PDM()` and `STM_SAI_IS_F4()` are the main capability helpers. `struct stm32_sai_conf` holds SoC-specific clock/capability hooks; `struct stm32_sai_data` is the shared runtime object for one SAI instance.

Dependencies: relies on Linux bitfield helpers (`GENMASK`, `FIELD_GET`, `BIT`), platform device/clock/device-tree types from transitive kernel headers, and on out-of-header code to populate `pdata`, `conf`, and `set_sync`.

Integration role: this is the ABI between the STM32 SAI parent device code and sub-block implementation. Almost every register access and capability decision in `stm32_sai_sub.c` is parameterized by these macros and structs.

Risks: heavy macro usage means version mismatches are easy to encode incorrectly; `SAI_XCR1_MCKDIV_MASK(x)`/`WIDTH(x)` depend on callers passing a version marker, not a width. The header also exposes raw MMIO semantics directly, so silent misuse in callers is possible.

Study notes: treat this as the hardware contract first. The most important concepts are clocking (`MCKDIV`, `NODIV`, `OSR`, `MCKEN`), synchronization (`SYNCEN`, GCR sync in/out), slot framing (`FRCR`/`SLOTR`), and feature gating by SoC version/capabilities.

## `sources/bpf-next/sound/soc/stm/stm32_sai_sub.c`
Purpose: ALSA SoC driver for one STM32 SAI sub-block (A or B), covering PCM playback/capture, optional S/PDIF transmit mode, clocking, DAI format configuration, DMA hookup, IRQ handling, and device-tree parsing.

Important symbols/configuration: `struct stm32_sai_sub_data` is the central runtime state, combining regmap, DMA config, clock handles, sync mode, slot/frame settings, IEC958 state, and clock-rate callbacks. Two `regmap_config`s split F4 vs H7/PDM register reach. The driver exposes DAI ops through `stm32_sai_pcm_dai_ops`/`ops2`, supports a registered MCLK provider via `stm32_sai_add_mclk_provider()`, and implements S/PDIF framing in `stm32_sai_pcm_process_spdif()` by rewriting DMA buffer samples with channel-status bits.

Dependencies: ALSA SoC core, DMAEngine PCM, common clock framework, regmap, OF/device-tree, PM runtime, and the shared definitions in `stm32_sai.h`. It depends on parent `stm32_sai_data` for bus clock, IRQ, capability flags, and cross-instance sync setup.

Integration role: this is the operational half of the STM32 SAI stack. It binds subnodes like `st,stm32-sai-sub-a/b`, registers PCM DMA and a CPU DAI, negotiates clocking with the parent SAI clock tree, and optionally exports/consumes an MCLK provider for machine drivers or external codecs.

Risks: clocking is the hardest path. `stm32_sai_set_parent_rate()` uses exclusive clock-rate ownership and accuracy heuristics; conflicts between shared sub-blocks can surface as `-EBUSY`. Several config writes intentionally ignore return values in helper paths, so transient bus-clock/register failures may be underreported. Sync/provider parsing is subtle and version-gated, especially for external sync not supported on F4. S/PDIF mode is playback-only and constrained to 32-bit PCM samples.

Study notes: read this in four passes: register access wrappers, clock tree logic, DAI format/slot/frame setup, then probe/OF parsing. The manual `clk_enable()` around regmap operations is important: the comment explicitly says the driver avoids regmap-managed clocking to prevent circular locking with the MCLK provider.

## `sources/bpf-next/sound/soc/stm/stm32_spdifrx.c`
Purpose: standalone STM32 S/PDIF receiver ASoC driver for capture, including PCM receive, IRQ-driven synchronization/error handling, and a secondary DMA path to capture channel-status/user bits from the CSR register stream.

Important symbols/configuration: `struct stm32_spdifrx_data` holds the regmap, kernel clock, PCM DMA, control-bit DMA channel/buffer, completions, IRQ state, and recovered channel/user data. `stm32_spdifrx_start_sync()` moves hardware into sync mode with retries and interrupt enables. `stm32_spdifrx_dma_complete()` reconstructs 24 channel-status bytes and 48 user bytes from the CSR DMA buffer. ALSA controls expose IEC958 capture status and user bits, plus mux-like controls for input selection and CS channel selection.

Dependencies: ALSA SoC and DMAEngine PCM, regmap, clock/reset frameworks, completion APIs, OF/platform driver plumbing, and Linux bitfield helpers. The matched regmap config currently only covers `"st,stm32h7-spdifrx"`.

Integration role: unlike `stm32_sai_sub.c`, this is a dedicated receive-only digital-audio block driver. It registers one capture DAI, one PCM DMA endpoint, an auxiliary control DMA channel (`"rx-ctrl"`), and exposes receiver metadata to userspace through IEC958 controls.

Risks: there are visible macro typos: `SPDIFRX_CR_INSEL_MASK` references `PDIFRX_CR_INSEL_SHIFT`, and `SPDIFRX_SR_WIDTH5_MASK` references `PDIFRX_SR_WIDTH5_SHIFT`; if those macros are used, this is a compile-time bug. In `stm32_spdifrx_isr()`, `sync_state = FIELD_GET(...) && SPDIFRX_SPDIFEN_SYNC` uses boolean `&&`, not a state comparison, so sync-state recovery logic is lossy. `stm32_spdifrx_get_ctrl_data()` ignores the return value in the public control getters, so stale/zeroed metadata can still be reported after timeout/failure.

Study notes: the interesting design point is the split between normal PCM DMA from `DR` and metadata DMA from `CSR`. To understand behavior, follow `trigger()` -> `start_sync()` -> ISR transition from SYNC to ENABLE, then separately the on-demand control-data path used by mixer controls.

## `sources/bpf-next/sound/soc/sunxi/Kconfig`
Purpose: Kconfig menu for Allwinner/Sunxi ASoC drivers in this directory.

Important symbols/configuration: toggles include `SND_SUN4I_CODEC`, `SND_SUN8I_CODEC`, `SND_SUN8I_CODEC_ANALOG`, `SND_SUN50I_CODEC_ANALOG`, `SND_SUN4I_I2S`, `SND_SUN4I_SPDIF`, `SND_SUN50I_DMIC`, and helper symbol `SND_SUN8I_ADDA_PR_REGMAP`. Dependencies encode SoC family, `OF`, `COMMON_CLK`, and `COMPILE_TEST`; several symbols select `SND_SOC_GENERIC_DMAENGINE_PCM`, `REGMAP_MMIO`, or `REGMAP`.

Dependencies: Kconfig-level dependencies tie feature visibility to architecture and required frameworks.

Integration role: this file is the build-time entry point for the Sunxi audio subtree; the `Makefile` keys off these symbols.

Risks: `SND_SUN8I_ADDA_PR_REGMAP` is hidden and only reachable via selects, so analog-control drivers implicitly depend on that helper being correct. `COMPILE_TEST` keeps non-native builds available, which helps coverage but can hide runtime DT/clock/reset assumptions.

Study notes: the symbol split reflects architecture: digital codec, analog-controls companion, external interface blocks (`I2S`, `SPDIF`), and DMIC are separate modules.

## `sources/bpf-next/sound/soc/sunxi/Makefile`
Purpose: maps the Kconfig symbols in this directory to object files.

Important symbols/configuration: one `obj-$(CONFIG_...) += ...` per driver, including `sun4i-codec.o`, `sun4i-i2s.o`, `sun4i-spdif.o`, `sun8i-codec-analog.o`, `sun50i-codec-analog.o`, `sun8i-codec.o`, `sun8i-adda-pr-regmap.o`, and `sun50i-dmic.o`.

Dependencies: purely build-system integration with Kbuild and the Kconfig symbols above.

Integration role: determines which Sunxi driver translation units are compiled into the kernel or modules.

Risks: none beyond the usual Kbuild coupling; helper modules like `sun8i-adda-pr-regmap.o` must be selected wherever required by analog drivers.

Study notes: useful as a manifest of the subsystem split. It confirms `sun50i-codec-analog.c` is a standalone companion, not linked into `sun4i-codec.o`.

## `sources/bpf-next/sound/soc/sunxi/sun4i-codec.c`
Purpose: large multi-SoC Allwinner internal-codec driver covering digital playback/capture engine programming, analog mixer/control descriptions, machine-card creation, jack/speaker GPIO handling, and per-SoC quirks from A10 through H616 and F1C100s.

Important symbols/configuration: `struct sun4i_codec` holds regmap, clocks, reset, GPIOs, regmap fields for FIFO control, and DMA descriptors. Runtime stream setup is in `sun4i_codec_*prepare*`, `*_hw_params*`, and `trigger`. The file embeds many SoC-specific `snd_soc_component_driver` definitions, DAPM widgets/routes, and `sun4i_codec_quirks` entries tying together regmap layout, FIFO offsets, reset needs, DMA burst size, and card-construction callbacks. Probe registers both a codec component and a dummy CPU DAI, then creates/registers an internal `snd_soc_card`.

Dependencies: ALSA SoC core, DAPM/TLV/jack APIs, DMAEngine PCM, regmap, clk/reset/gpio frameworks, OF match data, and devm-managed resource setup.

Integration role: this is both codec component driver and machine-card constructor for the internal codec path. It glues the codec block to an internal CPU DAI/platform endpoint, so boards using the integrated codec can work without a separate machine driver.

Risks: the file is unusually overloaded, mixing codec, CPU DAI, and card creation logic in one unit. `aux_dev` is a global static reused by A23/H3/V3s card constructors, which is a potential multi-instance/reentrancy hazard. SoC support is partly copy-forwarded with TODOs, especially H3/V3s/H616, so some analog/digital feature exposure is intentionally incomplete. There are several undocumented-bit workarounds called out in comments; those paths are fragile. H616 is marked playback-only in quirks/card setup, so capture capability differs materially from earlier entries.

Study notes: read from the bottom up: OF match table -> `quirks` structs -> probe -> stream programming helpers -> codec/card DAPM descriptions. The driver’s architecture is “one digital engine, many analog/front-end personalities.” The `regmap_field` abstraction is the key mechanism that hides register-offset variation across SoCs.

## `sources/bpf-next/sound/soc/sunxi/sun4i-i2s.c`
Purpose: multi-variant Allwinner I2S/TDM controller driver handling PCM DMA, clock divider programming, DAI format negotiation, channel/slot mapping, and runtime PM.

Important symbols/configuration: `struct sun4i_i2s_quirks` is the core abstraction layer: it supplies register layout, supported PCM formats, divider tables, field definitions, and callbacks for format/channel programming. `struct sun4i_i2s` stores clocks, regmap, reset, negotiated format/mclk/slots, DMA params, and regmap fields. `sun4i_i2s_set_clk_rate()` picks parent module clock rates and divider values based on sample rate, requested MCLK, slots, and slot width. Variant callbacks (`sun4i_i2s_set_chan_cfg`, `sun8i_i2s_set_chan_cfg`, `sun50i_h6_i2s_set_chan_cfg`; plus corresponding `set_soc_fmt` implementations) encode the major register-model differences across generations.

Dependencies: ALSA SoC, DMAEngine PCM, regmap, clocks, reset, OF/platform matching, runtime PM. The code expects a DT-provided bus clock (`apb`) and module clock (`mod`).

Integration role: registers a generic CPU DAI named by the matched device, with symmetric playback/capture capabilities and SoC-specific format constraints. It is the Sunxi digital serial-audio interface block used by external codecs or internal codec links.

Risks: clock programming is strict; unsupported MCLK oversample ratios, BCLK divisors, or slot widths fail hard. The driver stores `mclk_freq`, `slots`, and `slot_width` from prior DAI calls, so machine-driver ordering matters. `irq = platform_get_irq()` is fetched in probe but never used afterward in the visible code, suggesting either dead scaffolding or missing interrupt handling. Some variants advertise up to 8 channels, but the register programming paths are still specialized per generation and easy to misconfigure.

Study notes: the file is best understood as a variant table plus small generic core. The `quirks` entries at the bottom are the map for supported SoCs; each one selects divider tables, field positions, and channel-config logic. The H6/R329 paths are notably more TDM-oriented than the older A10/A31 code.

## `sources/bpf-next/sound/soc/sunxi/sun4i-spdif.c`
Purpose: Allwinner S/PDIF transmit driver for several SoCs, with IEC958 status controls, DMA playback hookup, clock/rate programming, and runtime PM.

Important symbols/configuration: `struct sun4i_spdif_dev` keeps clocks, reset, regmap, per-device DAI driver copy, DMA config, quirks, and a spinlock protecting IEC958 status register updates. `sun4i_spdif_configure()` does reset/FIFO init; `sun4i_spdif_hw_params()` chooses sample-width mode, non-audio/raw mode for 4-channel input, derives module clock rate and TX ratio, and writes `TXCFG`. IEC958 userspace controls are implemented by `sun4i_spdif_get_status*` and `sun4i_spdif_set_status()`, backed by `TXCHSTA0/1`.

Dependencies: ALSA SoC, DMAEngine PCM, regmap, clk/reset/runtime PM, OF match data, and `sound/asoundef.h` for IEC958 flags.

Integration role: exports a playback-only CPU DAI and PCM DMA interface for the hardware S/PDIF block. The quirks structure handles FIFO-offset and clock-tree differences, including split TX clock naming on A523.

Risks: capture is explicitly rejected even though the register map includes RX-related definitions; this file is TX-focused only. Rate support depends on exact fixed master-clock families and a quirk-specific `mclk_multiplier`; unsupported sample rates or odd clock trees fail. `sun4i_spdif_set_status()` directly rewrites channel-status registers and toggles NONAUDIO based on status bits, so userspace control changes can materially alter stream semantics.

Study notes: most of the visible RX register definitions are unused here; the active path is much narrower. The interesting SoC difference is clocking: H3 multiplies the internal clock target by 4, and A523 uses a separate TX clock name.

## `sources/bpf-next/sound/soc/sunxi/sun50i-codec-analog.c`
Purpose: companion analog-controls driver for the Allwinner A64 internal codec, separate from the digital codec block. It exposes mixers, gains, headphone/lineout/earpiece routing, microphone bias, and ADC/DAC analog widgets through ASoC/DAPM.

Important symbols/configuration: the file defines the analog register map in byte-sized offsets, then builds ASoC controls (`sun50i_a64_codec_controls`), route enums for headphone/lineout/earpiece source selection, DAPM widgets/routes, and bias-level behavior in `sun50i_a64_codec_set_bias_level()`. `sun50i_codec_hbias_event()` explicitly synchronizes MIC ADC enable with HBIAS power events. Probe initializes the regmap via `sun8i_adda_pr_regmap_init()`, configures optional internal bias resistor from firmware properties, and presets microphone-detect ADC timing.

Dependencies: ALSA SoC/DAPM/TLV, regmap, platform resources, and the helper header `sun8i-adda-pr-regmap.h` for the unusual analog register access method.

Integration role: this is not a standalone PCM engine. It is an auxiliary analog component meant to be linked by the digital codec/card driver, providing the analog-side widgets and controls absent from the digital block.

Risks: functionality is tightly coupled to the helper regmap backend and to cross-component DAPM/card-level linking; the comment explicitly notes that DAC/ADC widgets must be manually connected at card level because digital and analog belong to separate DAPM contexts. Firmware properties materially affect jack-bias behavior.

Study notes: focus on the separation of concerns: digital streaming is elsewhere, while this file only models analog routing/power. Bias management and headset-bias/jack-detect handling are the most integration-sensitive pieces.
