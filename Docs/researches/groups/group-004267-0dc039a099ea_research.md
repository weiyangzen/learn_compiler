## `sources/bpf-next/sound/soc/atmel/mchp-i2s-mcc.c`
- Purpose: ALSA SoC CPU DAI driver for Microchip multi-channel I2S/TDM controller, with DMAengine playback/capture, clock selection, TDM slot setup, and stop-drain interrupt handling.
- Important symbols: dense register/bitfield map for `MRA/MRB/CR/SR`; `struct mchp_i2s_mcc_dev` holds clock state, DMA config, format, TDM geometry, and ready waitqueues; SoC match data distinguishes `sam9x60` vs `sama7g5` (`data_pin_pair_num`, `has_fifo`).
- Dependencies/integration: platform driver with OF compatibles, `regmap`, `clk`, IRQ, `snd_soc_dai_ops`, and `snd_dmaengine_pcm`; machine drivers are expected to call `.set_fmt`, `.set_sysclk`, `.set_bclk_ratio`, `.set_tdm_slot` before `hw_params`.
- Risks: `gclk` is treated as optional in probe, but divider search uses `clk_round_rate(dev->gclk, ...)` without a null guard in master-clock paths; `MRA` write failure unwinds `gclk_use`, but `MRB` write failure does not; stop completion depends on interrupt-driven ready signaling and times out after 500 ms.
- Study notes: `hw_params` is the main policy hub; it derives bus format, channel/pin mapping, DMA chunk size, and source clock divisors, then rejects runtime reconfiguration if the controller is already active.

## `sources/bpf-next/sound/soc/atmel/mchp-pdmc.c`
- Purpose: ALSA SoC capture-only driver for the Microchip Pulse Density Microphone Controller, including PDM mic routing, oversampling/SINC filter control, DMA burst sizing, and a startup noise workaround.
- Important symbols: `struct mchp_pdmc` stores mic topology, filter settings, clock handles, runtime PM state, and `busy_stream`; mixer controls expose `Audio Filter`, `SINC Filter Order`, and custom channel-map controls over `mchp_pdmc_std_chmaps`.
- Dependencies/integration: relies on DT properties `microchip,mic-pos` and optional `microchip,startup-delay-us`; uses `regmap`, `pm_runtime`, DMAengine PCM with a `.process` callback that clears the channel index in captured samples.
- Risks: `busy_stream` is set in `hw_params` and never visibly cleared on stop/hw_free, so user controls may become permanently `-EBUSY` after first stream setup; `mchp_pdmc_chmap_ctl_put()` mutates the static global `mchp_pdmc_std_chmaps`, so channel maps are shared across instances/substreams; error exits after `atomic_set(&dd->busy_stream, 1)` do not restore the old state.
- Study notes: the device can dynamically map microphones by data pin and clock edge into ALSA channel positions, and the 50/150 ms noise workaround is explicitly tied to microphone power-up latency rather than controller timing.

## `sources/bpf-next/sound/soc/atmel/mchp-spdifrx.c`
- Purpose: capture-only S/PDIF receiver driver with DMA audio streaming plus IEC958 control surfaces for channel status, user data, lock/bad-format/signal state, and detected sample rate.
- Important symbols: `struct mchp_spdifrx_mixer_control` caches per-channel status/user data; interrupt handler populates those caches on `BLOCKEND` and `CSC(ch)`; `hw_params` programs endianness/data width and constrains `gclk` minimum rate to `rate * 12 * 64 + 1`.
- Dependencies/integration: platform + OF driver using `regmap`, runtime PM, DMAengine PCM, and ALSA mixer controls created in DAI probe; control getters use completions and runtime PM to either wait for fresh IRQ-backed metadata or read cached registers directly.
- Risks: visible typo `GENAMSK` in `SPDIFRX_MR_VBMODE_MASK` would not compile as shown; DAI format bitmap advertises `SNDRV_PCM_FMTBIT_U16_BE`, but `hw_params()` only handles signed 16-bit big-endian; several control `.get` callbacks return change booleans instead of plain `0`, which is unusual for ALSA control getters.
- Study notes: the driver distinguishes “clocks enabled” from “receiver triggered,” because some status bits are unreliable unless RX is actively enabled; that distinction explains repeated `dev->trigger_enabled` checks in control paths.

## `sources/bpf-next/sound/soc/atmel/mchp-spdiftx.c`
- Purpose: playback-only S/PDIF transmitter driver with DMA audio output and writable IEC958 channel-status/user-data controls.
- Important symbols: `struct mchp_spdiftx_mixer_control` holds 192-bit channel status and user data arrays under a spinlock; `hw_params()` derives multichannel mode, sample width, AES3 sample-frequency code, DMA burst, and sets `gclk = rate * 128`.
- Dependencies/integration: runtime PM + `regmap` + DMAengine PCM; control writes either push metadata immediately when idle or arm `CSRDY/UDRDY` interrupts so the ISR updates registers safely while TX is running.
- Risks: visible typo `GENAMSK` in `SPDIFTX_MR_MULTICH_MASK`; format bitmap advertises `U16_BE` while `hw_params()` handles `S16_BE`; the `mchp_spdiftx_ctrls[]` mask-control initializer contains a malformed `.access` initializer as shown, which looks compile-broken or at least misinitialized.
- Study notes: the driver intentionally serializes metadata writes against start/stop with a spinlock because channel-status/user-data updates share the same hardware window as trigger transitions.

## `sources/bpf-next/sound/soc/atmel/mikroe-proto.c`
- Purpose: small WM8731 machine driver for the MikroElektronika PROTO board.
- Important symbols: fixed board crystal `XTAL_RATE 12288000`; `snd_proto_init()` sets codec sysclk to `WM8731_SYSCLK_XTAL`; DAPM exposes “Microphone Jack” and “Headphone Jack”.
- Dependencies/integration: DT-driven card assembly from `model`, `audio-codec`, `i2s-controller`, and DAI format/clock-master properties; builds a single `snd_soc_dai_link` dynamically and registers via `devm_snd_soc_register_card`.
- Risks: global static `snd_proto` card means the driver is effectively single-instance; board routing is fixed to WM8731 analog pins and assumes a simple 1-link topology.
- Study notes: clock-provider parsing accepts either explicit phandles for bit/frame master or flag-style properties, but it requires both masters to resolve to the same endpoint.

## `sources/bpf-next/sound/soc/atmel/sam9g20_wm8731.c`
- Purpose: WM8731 machine driver for AT91SAM9G20-EK boards using the Atmel SSC audio block.
- Important symbols: fixed `MCLK_RATE 12000000`; `at91sam9g20ek_wm8731_init()` programs codec MCLK mode; static DAI link is I2S, non-inverted, codec bit/frame master; `ENABLE_MIC_INPUT` gates capture support at build time.
- Dependencies/integration: depends on `atmel_ssc_set_audio()/put_audio()`, DT properties `atmel,model`, `atmel,audio-routing`, `atmel,audio-codec`, and `atmel,ssc-controller`; non-devm card registration/unregistration is paired with SSC reservation.
- Risks: static global card/link structs make the driver effectively singleton and mutable across probe instances; error handling must keep SSC reference counts balanced, which this file does explicitly.
- Study notes: capture support is compiled out by default even though the DAPM graph still contains the mic path; the driver disables the pin in init rather than removing the route description.

## `sources/bpf-next/sound/soc/atmel/sam9x5_wm8731.c`
- Purpose: WM8731 machine driver for AT91SAM9x5-family boards.
- Important symbols: dynamic `snd_soc_card`/link allocation; codec sysclk uses `WM8731_SYSCLK_XTAL` at `12288000`; DAI link is configured for `DSP_A | NB_NF | CBP_CFP`.
- Dependencies/integration: DT supplies `atmel,model`, `atmel,audio-routing`, `atmel,audio-codec`, and `atmel,ssc-controller`; SSC instance ID is extracted from the controller alias and reserved with `atmel_ssc_set_audio()`.
- Risks: the error log for SSC reservation swaps format arguments, so the reported SSC ID vs error code is misleading; no DAPM routes are hardcoded, so correctness depends heavily on DT routing data.
- Study notes: unlike the older sam9g20 driver, this file allocates card/link/components per instance and uses `devm_snd_soc_register_card`, which makes lifecycle handling much simpler.

## `sources/bpf-next/sound/soc/atmel/tse850-pcm5142.c`
- Purpose: machine/board driver for the Axentia TSE-850, modelling relay-controlled loop/mixer routing and an analog regulator around a PCM5142 codec.
- Important symbols: `struct tse850_priv` caches GPIO/regulator state; custom DAPM ext controls back `MUX1`, `MUX2`, mixer “IN Switch”, and regulator-backed `ANA`; DAPM graph represents loop-through vs summed-output topology.
- Dependencies/integration: DT phandles `axentia,cpu-dai` and `axentia,audio-codec`; board controls use GPIO descriptors `axentia,add`, `axentia,loop1`, `axentia,loop2` and regulator `axentia,ana`; registers a single static card with a PCM512x codec DAI.
- Risks: comments explicitly say the DAPM routing model is only approximate for the real relay wiring; `tse850_put_mix()` manually toggles GPIO before `snd_soc_dapm_mixer_update_power()`, which the author notes may not be the ideal layering; static global card/link again implies single-instance assumptions.
- Study notes: regulator enum “Low/12V..20V” is not a direct voltage map; enum 0 intentionally drives the regulator to 2 V to avoid noisy pass-through behavior near the board’s 12 V supply.

## `sources/bpf-next/sound/soc/au1x/Kconfig`
- Purpose: Kconfig menu for Alchemy/Au1x ASoC support, split between older Au1000-class audio blocks and newer PSC-based blocks, plus board machine drivers.
- Important symbols/config: `SND_SOC_AU1XPSC`, `SND_SOC_AU1XAUDIO`, controller sub-options (`_I2S`, `_AC97`, `_AC97C`, `_I2SC`), and board configs `SND_SOC_DB1000` / `SND_SOC_DB1200`.
- Dependencies/integration: ties audio support to `MIPS_ALCHEMY`; AC97 options select `AC97_BUS`, `SND_AC97_CODEC`, and `SND_SOC_AC97_BUS`; board configs pull in controller and codec dependencies.
- Risks: board options combine multiple functional blocks under one symbol, so enabling a board driver also drags in controller/codec stacks that may not be needed independently.
- Study notes: the file documents the split between PSC+DBDMA designs and older DMA+AC97C/I2SC designs, which explains the parallel driver sets in this directory.

## `sources/bpf-next/sound/soc/au1x/Makefile`
- Purpose: build map for Au1x ASoC objects.
- Important symbols/config: separate composite objects for PSC DBDMA/I2S/AC97 and older DMA/AC97C/I2SC paths, plus board objects `snd-soc-db1000` and `snd-soc-db1200`.
- Dependencies/integration: `obj-$(CONFIG_...)` mirrors the Kconfig split exactly; board objects are built only when their board symbols are enabled.
- Risks: none in logic; the file is straightforward linkage glue.
- Study notes: this layout makes it easy to see that `db1200.o` is the single machine driver covering multiple board/product-ID variants.

## `sources/bpf-next/sound/soc/au1x/ac97c.c`
- Purpose: ASoC CPU DAI driver for the older Au1000/Au1500/Au1100 AC97 controller, including raw AC97 bus ops.
- Important symbols: raw register accessors `RD/WR`; AC97 read/write/reset helpers with retry loops and controller-specific timing; global singleton `ac97c_workdata` bridges ALSA AC97 bus ops back to the device context.
- Dependencies/integration: uses `psc.h` only for the shared `au1xpsc_audio_data` struct, but talks to a different AC97 block with file-local register definitions; DAI startup exports DMA IDs to the PCM DMA component.
- Risks: the singleton `ac97c_workdata` means only one active controller is supported; AC97 register transactions are polling-heavy and rely on short timing windows described as errata-sensitive.
- Study notes: probe powers up the controller, programs valid AC97 slots 3/4 for stereo, installs global AC97 bus ops, then registers a component/DAI pair named `alchemy-ac97c`.

## `sources/bpf-next/sound/soc/au1x/db1000.c`
- Purpose: minimal machine driver binding the `alchemy-ac97c` CPU DAI to the generic `ac97-codec` on DB1000/DB1500/DB1100 boards.
- Important symbols: one static DAI link `db1000_ac97_dai`; one static card `db1000_ac97`.
- Dependencies/integration: depends on the older Au1x audio stack (`alchemy-ac97c` plus `alchemy-pcm-dma.0`) and registers via `devm_snd_soc_register_card`.
- Risks: no DT or runtime configurability; hardwired component names mean platform device naming must match exactly.
- Study notes: this is pure fabric glue with no custom init, routing, or clock work.

## `sources/bpf-next/sound/soc/au1x/db1200.c`
- Purpose: combined machine-driver file for DB1200/DB1300/DB1550, covering both AC97 and WM8731 I2S audio paths.
- Important symbols: `db1200_pids[]` selects among six static cards; AC97 links bind to either generic AC97 or WM9712; I2S links use WM8731 with left-justified, codec-master format and a startup callback that sets codec XTAL sysclk.
- Dependencies/integration: platform-device ID matching, not DT; component names (`au1xpsc_ac97.*`, `au1xpsc_i2s.*`, `au1xpsc-pcm.*`) encode PSC indices directly.
- Risks: `db1200_i2s_startup()` ignores the return value from `snd_soc_dai_set_sysclk`; static cards/links are reused for all instances; the driver name is `db1200-ac97` even though the ID table also covers I2S and other boards.
- Study notes: the single probe function is just an ID-table switch over prebuilt cards, which keeps board logic centralized but makes naming and instance assumptions rigid.

## `sources/bpf-next/sound/soc/au1x/dbdma2.c`
- Purpose: DMAengine-like PCM component for Au12x0/Au1550 PSC audio using Alchemy descriptor-based DMA.
- Important symbols: `struct au1xpsc_audio_dmadata` tracks the DB-DMA channel, queued period ring state, and current stream position; TX/RX callbacks advance period state and immediately queue the next descriptor.
- Dependencies/integration: expects DMA IDs from the CPU DAI via `snd_soc_dai_get_dma_data`; allocates a 2-descriptor hardware ring and reconfigures descriptor width based on sample MSBs.
- Risks: 24-bit samples are silently widened to 32-bit DMA width; ring allocation is fixed to two descriptors regardless of ALSA period count, so the driver relies on callback refill cadence; direct use of `params->msbits` reflects older kernel-internal style.
- Study notes: `prepare()` seeds exactly two periods into hardware, then the ISR-based refill loop keeps the circular ALSA buffer moving.

## `sources/bpf-next/sound/soc/au1x/dma.c`
- Purpose: legacy PCM DMA component for Au1000/Au1500/Au1100 audio blocks using the older Au1000 DMA engine.
- Important symbols: `struct pcm_period` forms a circular linked list of buffer periods; `struct audio_stream` stores the active DMA channel and period ring; `au1000_dma_interrupt()` flips between DMA buffer 0 and 1 and refills the just-completed half.
- Dependencies/integration: obtains per-stream DMA IDs from the CPU DAI and uses Au1000-specific DMA APIs such as `request_au1000_dma()`, `set_dma_addr0/1()`, and `get_dma_residue()`.
- Risks: uses `virt_to_phys(runtime->dma_area)` on the PCM buffer, so it assumes direct/compatible memory mapping rather than generic DMA addresses; pointer calculation is residue-based and has an explicit `-1` fixup, which suggests edge-case fragility.
- Study notes: unlike `dbdma2.c`, this driver builds a software circular list of all ALSA periods and feeds them through the legacy double-buffer DMA hardware.

## `sources/bpf-next/sound/soc/au1x/i2sc.c`
- Purpose: CPU DAI driver for the older Au1000/Au1500/Au1100 I2S controller.
- Important symbols: `CFG_*` bits control format, inversions, FIFO enables, and sample size; `au1xi2s_set_fmt()` translates ASoC DAI format into controller config; `au1xi2s_trigger()` powers the block up/down and enables TX or RX FIFO.
- Dependencies/integration: requires platform resources for MMIO and two DMA channels; DAI startup passes DMA IDs to the PCM DMA component; PM hooks only power down the controller.
- Risks: comments say the controller clock must already be `256x` sample rate, but the driver itself never negotiates or validates that; it only supports provider clocking in `set_fmt()`; format handling uses older `MSB/LSB` naming rather than newer explicit left/right-justified terminology.
- Study notes: `hw_params()` only stores the sample-size bits in `ctx->cfg`; actual hardware programming is deferred to trigger-time power-up.

## `sources/bpf-next/sound/soc/au1x/psc-ac97.c`
- Purpose: PSC-based AC97 CPU DAI driver for Au12x0/Au1550, plus AC97 bus ops for codec register access and reset.
- Important symbols: singleton `au1xpsc_ac97_workdata`; `au1xpsc_ac97_read/write()` poll `PSC_AC97EVNT_CD`; `au1xpsc_ac97_hw_params()` enforces one shared sample width/rate across active streams and re-enables the controller around config changes.
- Dependencies/integration: uses PSC register macros from `psc.h` and SoC register definitions from `<asm/mach-au1x00/au1xxx_psc.h>`; DAI startup supplies DMA IDs to the PSC PCM component.
- Risks: only one controller instance is supported because AC97 bus ops are global and context lookup is singleton-based; stop path busy-waits on `PSC_AC97STAT_TB/RB`; rate and sample width mismatches are rejected once either direction is already active.
- Study notes: probe preserves the PSC clock-source selection, switches the PSC into AC97 mode, names the DAI after the device instance, and installs global AC97 ops before component registration.

## `sources/bpf-next/sound/soc/au1x/psc-i2s.c`
- Purpose: PSC-based I2S CPU DAI driver for Au12x0/Au1550, with both playback and capture and late hardware bring-up.
- Important symbols: `au1xpsc_i2s_set_fmt()` translates format/inversion/mastering into `PSC_I2SCFG_*`; `au1xpsc_i2s_configure()` enables the PSC and waits for `SR/DR`; `au1xpsc_i2s_start/stop()` manage FIFO clear, stream start/stop, and PSC suspend when both sides are idle.
- Dependencies/integration: relies on PSC MMIO plus DMA resources; probe preselects PSC I2S mode and leaves final readiness checks until trigger time because external clocks may be absent while idle.
- Risks: file header says only slave mode is supported, but `set_fmt()` visibly accepts both codec-provider and codec-consumer clocking, so comments and behavior are not fully aligned; stream start waits with large polling loops and returns `-ETIMEDOUT` on missing clocks.
- Study notes: the late-configuration design is intentional and important; ASoC power management may shut down the codec clock source until the stream is actually triggered.

## `sources/bpf-next/sound/soc/au1x/psc.h`
- Purpose: shared private header for Alchemy PSC audio drivers.
- Important symbols: `struct au1xpsc_audio_data` stores MMIO base, cached config/rate, embedded DAI driver, PM scratch registers, mutex, and DMA IDs; macro helpers derive PSC/I2S/AC97 register offsets from `mmio`.
- Dependencies/integration: included by both controller drivers and some legacy files to reuse the same context layout.
- Risks: the struct mixes generic fields with driver-specific reuse, so unrelated controllers can still depend on it informally, as seen in `ac97c.c`.
- Study notes: the embedded `snd_soc_dai_driver dai_drv` enables per-instance DAI naming in PSC drivers.

## `sources/bpf-next/sound/soc/bcm/Kconfig`
- Purpose: Kconfig menu for Broadcom ASoC platform drivers.
- Important symbols/config: `SND_BCM2835_SOC_I2S`, `SND_SOC_CYGNUS`, and `SND_BCM63XX_I2S_WHISTLER`; BCM2835 selects generic DMAengine PCM and `REGMAP_MMIO`, BCM63xx selects `REGMAP_MMIO`.
- Dependencies/integration: ties BCM2835 to `ARCH_BCM2835 || COMPILE_TEST`, Cygnus to `ARCH_BCM_CYGNUS || COMPILE_TEST`, and leaves BCM63xx without an explicit arch dependency.
- Risks: BCM63xx lacking an architecture dependency broadens compile visibility, which is useful for build coverage but can hide platform assumptions until runtime.
- Study notes: the menu only covers platform/CPU-side pieces; actual codec/machine drivers live elsewhere.

## `sources/bpf-next/sound/soc/bcm/Makefile`
- Purpose: object linkage for Broadcom ASoC drivers.
- Important symbols/config: `snd-soc-bcm2835-i2s`, `snd-soc-cygnus`, and `snd-soc-63xx`; the BCM63xx object is a composite of controller and PCM support files.
- Dependencies/integration: directly mirrors the three Kconfig symbols.
- Risks: none beyond normal build glue.
- Study notes: Cygnus is built from separate PCM and SSP pieces, while BCM2835 is a single controller file and BCM63xx is a 2-file bundle.

## `sources/bpf-next/sound/soc/bcm/bcm2835-i2s.c`
- Purpose: BCM2835 PCM/I2S CPU DAI driver with clock management, 2-channel/TDM slot mapping, regmap-backed register programming, and DMAengine PCM hookup.
- Important symbols: `struct bcm2835_i2s_dev` stores format, slot masks, frame geometry, regmap, and clock state; `bcm2835_i2s_hw_params()` is the central formatter, deriving frame sync shape, channel positions, and master/slave bits; `bcm2835_i2s_clear_fifos()` handles FIFO reset while preserving active state.
- Dependencies/integration: OF platform driver using `regmap`, a single clock, and manual DT address parsing for DMA base; DAI supports `.set_fmt`, `.set_bclk_ratio`, and `.set_tdm_slot`, then exports identical FIFO DMA addresses for playback/capture.
- Risks: driver is fundamentally limited to exactly two active channels even in TDM mode and rejects masks without exactly two bits; FIFO-clear sync polling is explicitly noted as unreliable in slave mode; `set_bclk_ratio()` repurposes the ratio into a 2-slot frame definition, which is convenient but non-obvious.
- Study notes: logical-to-physical slot conversion is a key detail for I2S/left/right-justified modes, where logical odd slots live in the second frame half rather than immediately after even slots.

## `sources/bpf-next/sound/soc/bcm/bcm63xx-i2s-whistler.c`
- Purpose: Broadcom BCM63xx “Whistler” I2S CPU DAI driver, primarily configuring TX/RX blocks and coordinating which side drives bus clocks.
- Important symbols: regmap access policy helpers; `bcm63xx_i2s_startup()` enables data/clock paths and assigns master/slave mode based on the other direction’s current state; `bcm63xx_i2s_hw_params()` sets the I2S clock rate directly from the PCM sample rate.
- Dependencies/integration: depends on shared register definitions and `struct bcm_i2s_priv` from `bcm63xx-i2s.h`, plus external PCM glue via `bcm63xx_soc_platform_probe()/remove()` not shown here.
- Risks: only stereo `S32_LE` is exposed; there is no `.set_fmt`, so bus protocol assumptions are fixed in hardware defaults/other layers; TX/RX mastership handoff is stateful and cross-coupled, so concurrent stream transitions deserve close review.
- Study notes: the controller treats TX and RX as independently capable clock masters, but the driver enforces that only one side should generate bus clocks at a time.

## `sources/bpf-next/sound/soc/bcm/bcm63xx-i2s.h`
- Purpose: shared register and private-structure header for BCM63xx I2S + PCM support.
- Important symbols: register offsets/bit masks for TX/RX blocks, IRQ thresholds, descriptor FIFOs, slave/master mode bits, and `I2S_MISC_CFG`; `struct bcm_i2s_priv` carries device, regmap, clock, active substreams, and DMA descriptor pointers.
- Dependencies/integration: declares the external PCM helper entry points `bcm63xx_soc_platform_probe/remove`; also references `struct i2s_dma_desc`, which must come from another file outside this prompt.
- Risks: the header is tightly coupled to an unseen PCM implementation and DMA descriptor definition, so it is not independently meaningful without the rest of the BCM63xx stack.
- Study notes: TX/RX descriptor FIFO depth constants and threshold masks explain the controller-side IRQ setup done in `bcm63xx-i2s-whistler.c`.
