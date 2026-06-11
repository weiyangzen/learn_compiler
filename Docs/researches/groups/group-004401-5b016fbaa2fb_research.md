## `sources/bpf-next/sound/soc/uniphier/aio-dma.c`
- Purpose: ALSA SoC PCM/compress DMA glue for UniPhier AIO. It owns PCM hw caps, IRQ dispatch, ring-buffer synchronization, trigger/pointer/mmap hooks, and component/platform registration.
- Important symbols: `uniphier_aiodma_hw` constrains period/buffer sizes; `aiodma_pcm_irq()` and `aiodma_compr_irq()` advance thresholds and notify ALSA; `uniphier_aiodma_prepare()` programs DMA channel/ring buffer; `uniphier_aiodma_trigger()` only handles `START`/`STOP`; `uniphier_aiodma_soc_register_platform()` sets up MMIO regmap, shared IRQ, and component registration.
- Dependencies/integration: depends heavily on helpers declared in `aio.h` (`aiodma_*`, `uniphier_aio_compress_ops`) plus ALSA core/ASoC APIs and platform IRQ/regmap infrastructure. It is the runtime transfer layer under the SoC-specific AIO topology files.
- Risks: trigger ignores other common commands (`PAUSE`, `RESUME`, `SUSPEND`) except warning; IRQ path assumes `sub->substream` and/or `sub->cstream` are valid when `running`; `mmap` remaps `runtime->dma_addr` directly, so DMA allocation/mask correctness is critical.
- Study notes: the core state variable is `sub->threshold`, updated under `sub->lock`; playback/capture position comes from `rd_offs` vs `wr_offs` depending on `PORT_DIR_OUTPUT`.

## `sources/bpf-next/sound/soc/uniphier/aio-ld11.c`
- Purpose: static LD11/LD20 SoC description for UniPhier AIO. It maps logical streams to hardware blocks, publishes DAI capabilities, PLL enable defaults, and OF match data.
- Important symbols: `uniphier_aio_ld11[]` encodes SW mapping (`rb`, `ch`, `iif/oif`, `iport/oport`, `och`) per endpoint; `uniphier_aio_dai_ld11[]` defines playback/capture formats/rates/channels and binds SoC-specific DAI ops; `uniphier_aio_ld11_spec` vs `uniphier_aio_ld20_spec` differ mainly in `addr_ext`.
- Dependencies/integration: consumes names/IDs/structs from `aio.h` and external ops like `uniphier_aio_i2s_ld11_ops`, `uniphier_aio_spdif_ld11_ops*`; `uniphier_aio_probe/remove` come from the common UniPhier core.
- Risks: shared routing numbers are board-critical static data; compress and non-compress SPDIF outputs share the same `rb/ch/oif/oport`, so higher-level code must serialize or otherwise manage contention.
- Study notes: this file is data-driven, so understanding the driver means correlating `.swm` selectors with virtual register maps described in `aio.h`/`aio-reg.h`.

## `sources/bpf-next/sound/soc/uniphier/aio-pxs2.c`
- Purpose: PXs2-specific UniPhier AIO topology/capability table, analogous to `aio-ld11.c` but with a smaller endpoint set and different routing.
- Important symbols: `uniphier_aio_pxs2[]` defines line/aux/HDMI/SPDIF paths; `uniphier_aio_dai_pxs2[]` exposes corresponding DAI capabilities and binds `uniphier_aio_i2s_pxs2_ops` or `uniphier_aio_spdif_pxs2_ops*`; `uniphier_aio_pxs2_spec` is the exported chip description.
- Dependencies/integration: same common UniPhier AIO core and `aio.h` abstractions; OF `compatible = "socionext,uniphier-pxs2-aio"` selects this layout during `uniphier_aio_probe`.
- Risks: SPDIF PCM and compressed variants again share physical resources; rates are mostly fixed at 48 kHz, so board/user expectations must match these static limits.
- Study notes: compare with LD11 to see how chip support is added by declarative tables instead of per-SoC control logic.

## `sources/bpf-next/sound/soc/uniphier/aio-reg.h`
- Purpose: register/bitfield header for UniPhier AIO MMIO programming, covering virtual map selectors, ports, SRC, DMA/ring-buffer blocks, interrupt registers, and SPDIF framing helpers.
- Important symbols: `A2*MAPCTR*` macros define virtual-to-real selector registers; `IPORTMX*`/`OPORTMX*` cover port format/clocking; `PBINMX*`/`PBOUTMX*` define memory formats; `CDA2D_*` define DMA channel and ring-buffer registers; `SBF_()` helps build IEC61937 repetition fields.
- Dependencies/integration: paired with `aio.h` abstractions and used by hidden implementation files to translate selector tables into MMIO writes. It also embeds constants derived from IEC61937 enums/frame lengths from `aio.h`.
- Risks: several masks/shifts are subtle and packed; misuse can silently misroute audio or misprogram clocking. There is no type safety around selector indexes or register space choice.
- Study notes: this file is the hardware contract. The comments split blocks by functional unit and are useful for mapping `uniphier_aio_swmap` selectors to actual address ranges.

## `sources/bpf-next/sound/soc/uniphier/aio.h`
- Purpose: common UniPhier AIO public header defining enums, stream names/IDs, topology structs, runtime state structs, and cross-file function prototypes.
- Important symbols: `struct uniphier_aio_swmap` models the virtual selector topology; `struct uniphier_aio_spec` and `struct uniphier_aio_chip_spec` describe SoC static data; `struct uniphier_aio_sub` carries PCM/compress runtime state, DMA/ring-buffer counters, and pass-through/IEC61937 fields; `uniphier_priv()` maps CPU DAI IDs to `chip->aios[]`.
- Dependencies/integration: included by all UniPhier source files; ties SoC description files, DMA layer, and common control code together. Exposes required external ops and helper entry points.
- Risks: `struct uniphier_aio_sub` mixes PCM and compress state in one object, so callers must respect which fields are valid; many fields are shared with IRQ context and require `lock`.
- Study notes: the large comment on “SoftWare MAPping” is the key architectural note for the whole UniPhier driver family.

## `sources/bpf-next/sound/soc/uniphier/evea.c`
- Purpose: codec driver for the UniPhier EVEA ADC/DAC block, exposing three DAIs, DAPM widgets/routes, custom power sequencing, and switch controls for line/headphone paths.
- Important symbols: `struct evea_priv` stores clocks, resets, regmap, and software switch states; `evea_set_power_state_on/off()` perform power/reset sequencing; `evea_update_switch_{lin,lo,hp}()` manipulate codec registers based on ALSA controls; `soc_codec_evea` and `soc_dai_evea[]` register the component/DAIs.
- Dependencies/integration: uses regmap MMIO, clock/reset framework, ALSA component/DAPM/control APIs. Intended to pair with a machine/CPU DAI that routes streams to `"evea-line1"`, `"evea-hp1"`, `"evea-lo2"`.
- Risks: switch state lives in software and is replayed on resume; any missed register bit or reset ordering issue can desynchronize visible control state from hardware. Probe enables clocks/resets before acquiring `rst_adamv`, because the comment says ADAMV hangs if EXIV reset is asserted.
- Study notes: this is a good example of a codec driver that uses DAPM mostly for topology while relying on explicit regmap writes for analog power behavior.

## `sources/bpf-next/sound/soc/ux500/Kconfig`
- Purpose: build-time selection for Ux500 ASoC support.
- Important symbols: `SND_SOC_UX500` is the umbrella option; `SND_SOC_UX500_PLAT_DMA` selects `SND_SOC_GENERIC_DMAENGINE_PCM`; `SND_SOC_UX500_MACH_MOP500` pulls in AB8500 codec plus MSP-I2S and DMA platform pieces.
- Dependencies/integration: ties machine, platform, and codec choices together through `depends on` and `select`.
- Risks: `select` forces dependencies in a kernel-wide way; enabling the machine driver implicitly brings in both platform drivers.
- Study notes: the menu makes clear the subsystem split: CPU/platform (`MSP_I2S`, DMA) versus machine (`MOP500`).

## `sources/bpf-next/sound/soc/ux500/Makefile`
- Purpose: maps Ux500 config symbols to object bundles.
- Important symbols: `snd-soc-ux500-plat-msp-i2s-y`, `snd-soc-ux500-plat-dma-y`, and `snd-soc-ux500-mach-mop500-y`.
- Dependencies/integration: shows the file-level composition: MSP DAI depends on both `ux500_msp_dai.o` and `ux500_msp_i2s.o`; machine support depends on both `mop500.o` and `mop500_ab8500.o`.
- Risks: none in logic; it is a direct build manifest.
- Study notes: useful for understanding module boundaries before reading code.

## `sources/bpf-next/sound/soc/ux500/mop500.c`
- Purpose: MOP500 machine driver wiring Ux500 MSP CPU DAIs to AB8500 codec DAIs, with OF-based phandle resolution.
- Important symbols: `mop500_dai_links[]` defines two links (`ux500-msp-i2s.1` and `.3`) to AB8500 DAIs; `mop500_of_probe()` replaces static component names with DT nodes and optional card name; `mop500_probe()` registers `mop500_card`.
- Dependencies/integration: depends on `mop500_ab8500_ops`/`mop500_ab8500_machine_init`, CPU/platform names from MSP driver, and DT properties `stericsson,cpu-dai`, `stericsson,audio-codec`, `stericsson,card-name`.
- Risks: `mop500_remove()` gets the card from `platform_get_drvdata(pdev)`, but this file never explicitly sets platform drvdata; it relies on ASoC registration side effects. OF node refcount handling is manual and easy to get wrong.
- Study notes: this file is mostly card assembly; actual clocking/slot policy lives in `mop500_ab8500.c`.

## `sources/bpf-next/sound/soc/ux500/mop500_ab8500.c`
- Purpose: machine-specific policy between MOP500 and AB8500: clock source selection, TDM slot programming, consistency checks across links, and DAPM/control defaults.
- Important symbols: global `tx_slots`/`rx_slots` and `mop500_ab8500_usage/rate/channels` enforce cross-link consistency; `mop500_ab8500_set_mclk()` switches `intclk` parent; `mop500_ab8500_hw_params()` chooses DAI format, driver mode, slot masks, and codec/CPU slot width; `mop500_ab8500_machine_init()` allocates drvdata, acquires clocks, installs controls, and disables many DAPM pins.
- Dependencies/integration: uses AB8500 codec headers, CPU DAI APIs (`set_tdm_slot`, `runtime_set_dai_fmt`), and card-level controls. `mop500.c` attaches these ops to both links.
- Risks: cross-stream consistency is global static state, so concurrent or multi-card scenarios are tightly coupled; clock handles use `clk_get`/`clk_put` rather than devm and warnings allow partially initialized clock state.
- Study notes: the 8-channel case switches to `DRIVERMODE_CODEC_ONLY` and forces codec slot width `20`, a notable policy quirk worth tracing against the codec driver.

## `sources/bpf-next/sound/soc/ux500/mop500_ab8500.h`
- Purpose: minimal interface header for the MOP500/AB8500 machine helper.
- Important symbols: exports `mop500_ab8500_ops`, `mop500_ab8500_machine_init()`, and `mop500_ab8500_remove()`.
- Dependencies/integration: consumed by `mop500.c`.
- Risks: none beyond normal declaration/header coupling.
- Study notes: confirms the machine split: board file owns DAI links, helper owns ops/init/remove.

## `sources/bpf-next/sound/soc/ux500/ux500_msp_dai.c`
- Purpose: ALSA DAI driver for the Ux500 MSP block, translating ASoC formats/TDM settings into `ux500_msp_config`, managing clocks/regulator/OPP, and binding DMAengine metadata.
- Important symbols: `setup_*` helpers build protocol descriptors and clocking for I2S or DSP_A/B PCM; `ux500_msp_dai_prepare()` opens/configures the MSP and raises APE OPP based on computed bit clock; `ux500_msp_dai_set_dai_fmt()` and `ux500_msp_dai_set_tdm_slot()` validate/store stream format policy; `ux500_msp_drv_probe()` allocates drvdata, gets regulator/clocks, initializes MSP core, registers component, then registers the PCM platform.
- Dependencies/integration: sits above `ux500_msp_i2s.c` hardware control and beside `ux500_pcm.c` DMA platform. Machine drivers call its DAI ops to select format/slots/sysclk.
- Risks: some inversion combinations are accepted in `set_dai_fmt()` (`IB_IF`) but `setup_clocking()` only handles `NB_NF` and `NB_IF`; `prepare()` ignores the return value of `setup_msp_config()` and proceeds with possibly incomplete config.
- Study notes: this is the main policy layer for Ux500 audio; follow `drvdata->fmt`, `slots`, `tx_mask`, `rx_mask`, and `master_clk` through the helper chain.

## `sources/bpf-next/sound/soc/ux500/ux500_msp_dai.h`
- Purpose: shared constants and private driver-data definition for the Ux500 MSP DAI layer.
- Important symbols: supported rates/formats (`UX500_I2S_RATES`, `UX500_I2S_FORMATS`), frame-period constants, `enum ux500_msp_clock_id`, and `struct ux500_msp_i2s_drvdata`.
- Dependencies/integration: included by `ux500_msp_dai.c`; references hardware-layer types from `ux500_msp_i2s.h`.
- Risks: header exposes mutable internals (`fmt`, masks, OPP flag) to the implementation without encapsulation.
- Study notes: `UX500_I2S_FORMATS` is only `S16_LE`, even though some hw_params paths inspect `S32_LE`; that mismatch is worth checking in surrounding code.

## `sources/bpf-next/sound/soc/ux500/ux500_msp_i2s.c`
- Purpose: low-level MSP hardware programming for protocol descriptors, bit-clock generation, multichannel setup, FIFO flushing, open/close, and trigger control.
- Important symbols: static `prot_descs[]` provide default I2S/PCM/companded PCM descriptors; `configure_protocol()`, `setup_bitclk()`, and `configure_multichannel()` translate `ux500_msp_config` into register writes; `ux500_msp_i2s_open()` validates direction/busy state, programs GCR, enables MSP, and flushes FIFOs; `ux500_msp_i2s_close()` tears everything down and zeroes registers when both directions are idle.
- Dependencies/integration: driven exclusively via `ux500_msp_dai.c`; uses raw `readl/writel` against registers/macros from `ux500_msp_i2s.h`.
- Risks: `disable_msp()` sets `disable_rx = dir & MSP_DIR_TX`, which looks like a likely bug because RX-disable tests TX bit; `enable_msp()` ignores negative return from `configure_protocol()` and `setup_bitclk()` because callers do not check it directly here.
- Study notes: the code distinguishes “default protocol descriptor” versus fully custom descriptor. Understanding `ux500_msp_config` is enough to follow most register writes.

## `sources/bpf-next/sound/soc/ux500/ux500_msp_i2s.h`
- Purpose: hardware register definitions, bit macros, protocol enums, and configuration structs for the Ux500 MSP controller.
- Important symbols: MMIO offsets (`MSP_GCR`, `MSP_TCF`, `MSP_RCF`, `MSP_SRG`, etc.), bitfield helpers, protocol/clock/data enums, `struct msp_protdesc`, `struct msp_multichannel_config`, `struct ux500_msp_config`, and `struct ux500_msp`.
- Dependencies/integration: foundational header for both DAI policy and low-level programming.
- Risks: dense macro-heavy bit packing can hide mistakes; multiple enums overlap semantically (`msp_direction` and `i2s_direction_t`) which increases confusion.
- Study notes: this file is the best reference for interpreting the many shifts/masks used in `ux500_msp_i2s.c`.

## `sources/bpf-next/sound/soc/ux500/ux500_pcm.c`
- Purpose: DMAengine PCM platform wrapper for Ux500 MSP.
- Important symbols: `ux500_pcm_prepare_slave_config()` derives DMA slave config from hw_params and CPU DAI DMA data, forcing 2-byte bus width and burst size 4; `ux500_pcm_register_platform()` / `_unregister_platform()` wrap `snd_dmaengine_pcm_register/unregister`.
- Dependencies/integration: paired with `ux500_msp_dai_of_probe()` which sets DAI DMA addresses; selected by `SND_SOC_UX500_PLAT_DMA`.
- Risks: local constants defining period/buffer limits are unused here, so runtime constraints come from generic DMAengine PCM rather than these file-level numbers.
- Study notes: this file is intentionally thin; most runtime behavior is delegated to generic DMAengine PCM.

## `sources/bpf-next/sound/soc/ux500/ux500_pcm.h`
- Purpose: tiny header for Ux500 PCM platform registration.
- Important symbols: exports `ux500_pcm_register_platform()` and `ux500_pcm_unregister_platform()`.
- Dependencies/integration: used by `ux500_msp_dai.c` and machine/platform assembly.
- Risks: none.
- Study notes: `linux/workqueue.h` is included but not used in the visible file set.

## `sources/bpf-next/sound/soc/xilinx/Kconfig`
- Purpose: Kconfig menu for Xilinx ASoC IP blocks.
- Important symbols: `SND_SOC_XILINX_I2S`, `SND_SOC_XILINX_AUDIO_FORMATTER`, `SND_SOC_XILINX_SPDIF`.
- Dependencies/integration: independent feature toggles for three separate drivers; help text explains AES/PCM conversion roles.
- Risks: no explicit dependency lines here, so build availability relies on broader kernel symbol context.
- Study notes: the formatter is positioned as the DMA/platform side, not the serial interface side.

## `sources/bpf-next/sound/soc/xilinx/Makefile`
- Purpose: object mapping for the Xilinx sound drivers.
- Important symbols: `snd-soc-xlnx-i2s-y`, `snd-soc-xlnx-formatter-pcm-y`, `snd-soc-xlnx-spdif-y`.
- Dependencies/integration: one source file per config symbol.
- Risks: none.
- Study notes: confirms there is no shared helper object in this subset; each IP block is self-contained.

## `sources/bpf-next/sound/soc/xilinx/xlnx_formatter_pcm.c`
- Purpose: ASoC PCM/platform driver for Xilinx audio formatter IP, handling ring-buffer programming, IRQ-driven period completion, clock ratio setup, and optional AES channel-status parsing.
- Important symbols: `struct xlnx_pcm_drv_data` stores MMIO base, direction presence, IRQs, stream pointers, and `sysclk`; `xlnx_formatter_pcm_open()` reads core config to derive transfer mode/channel limit and enables IOC IRQs; `xlnx_formatter_pcm_hw_params()` programs DMA buffer addresses, data width, active channels, periods, and per-channel byte count; MM2S/S2MM IRQ handlers call `snd_pcm_period_elapsed()`.
- Dependencies/integration: component driver only, intended to pair with external Xilinx I2S/SPDIF DAIs. Uses DT-named IRQs (`irq_mm2s`, `irq_s2mm`) and clock `s_axi_lite_aclk`.
- Risks: control register bitfields are ORed in `hw_params()` without clearing prior width/channel fields first, so repeated reconfiguration could accumulate stale bits; `kzalloc_obj(*stream_data)` relies on newer allocation helpers; close path ignores reset failure for return code.
- Study notes: transfer-mode constants (`AES_TO_AES`, `AES_TO_PCM`, `PCM_TO_PCM`, `PCM_TO_AES`) are inferred from hardware config bits, not ALSA format selection.

## `sources/bpf-next/sound/soc/xilinx/xlnx_i2s.c`
- Purpose: CPU DAI driver for Xilinx I2S transmitter/receiver soft IP, including dynamic DAI description from DT properties and optional sysclk-based sample-rate constraints.
- Important symbols: `struct xlnx_i2s_drv_data` embeds a per-device `snd_soc_dai_driver`; `xlnx_i2s_set_sysclk()` populates a ratnum constraint based on sample width/channels; `xlnx_i2s_hw_params()` computes and programs SCLK divisor and per-channel enable registers; `xlnx_i2s_trigger()` toggles the core enable bit.
- Dependencies/integration: uses DT properties `xlnx,num-channels` and `xlnx,dwidth`, and distinct compatibles for tx vs rx. Meant to connect to the formatter or another platform DMA layer.
- Risks: no `.remove` handler, so teardown is fully devm-based; only 16- and 24-bit PCM formats are accepted; channel count from DT is doubled (`* 2`), so the property encodes stereo pairs rather than total channels.
- Study notes: the rate constraint path is important: if sysclk is set, runtime rates are restricted to divisors representable by 8-bit `I2STIM`.

## `sources/bpf-next/sound/soc/xilinx/xlnx_spdif.c`
- Purpose: Xilinx SPDIF CPU DAI driver for playback or capture, including soft reset, clock divider programming, RX stream detection via channel-status IRQ, and basic trigger control.
- Important symbols: `struct spdif_dev_data` holds mode, audio clock, channel-status waitqueue, and MMIO/clock state; `xlnx_spdif_hw_params()` maps derived divider values to encoded hardware settings; `rx_stream_detect()` waits up to 40 ms for channel-status update before allowing capture start; probe selects tx vs rx DAI based on `xlnx,spdif-mode`.
- Dependencies/integration: DT properties `xlnx,spdif-mode` and `xlnx,aud_clk_i`; receiver path requires an IRQ and uses a waitqueue for stream presence gating.
- Risks: startup enables global IRQs for capture but shutdown just resets the core; divider support is discrete, so unsupported clock/rate combinations fail even if mathematically close.
- Study notes: this driver exposes raw PCM capabilities, but receive readiness depends on AES channel-status traffic, not just DMA/clock availability.

## `sources/bpf-next/sound/soc/xtensa/Kconfig`
- Purpose: Kconfig entry for the Xtensa FPGA I2S master driver.
- Important symbols: `SND_SOC_XTFPGA_I2S` selects `REGMAP_MMIO`.
- Dependencies/integration: positioned as part of a larger XTFPGA audio subsystem.
- Risks: none in-file.
- Study notes: this is a single-driver menu, unlike the broader Xilinx/Ux500 menus.

## `sources/bpf-next/sound/soc/xtensa/Makefile`
- Purpose: build manifest for the Xtensa FPGA I2S driver.
- Important symbols: `snd-soc-xtfpga-i2s-y := xtfpga-i2s.o`.
- Dependencies/integration: one module/object under `CONFIG_SND_SOC_XTFPGA_I2S`.
- Risks: none.
- Study notes: confirms the driver is monolithic rather than split into CPU/platform pieces.

## `sources/bpf-next/sound/soc/xtensa/xtfpga-i2s.c`
- Purpose: combined CPU DAI plus PCM platform driver for the Cadence/Xtensa FPGA I2S controller, using PIO from ALSA DMA area into the hardware FIFO and threaded IRQ refill.
- Important symbols: `struct xtfpga_i2s` tracks regmap/clock, active substream under RCU, FIFO thresholds, and a format-specific `tx_fn`; macro-generated `xtfpga_pcm_tx_*()` functions push mono/stereo 16/32-bit frames into FIFO; `xtfpga_pcm_refill_fifo()` and `xtfpga_i2s_threaded_irq_handler()` manage level/underrun IRQs and TX enable; `xtfpga_i2s_hw_params()` sets resolution, clock ratio, and FIFO trigger level.
- Dependencies/integration: self-contained ALSA component+DAI; uses regmap MMIO, runtime PM, and threaded shared IRQ. No separate DMA engine driver despite using managed PCM buffers.
- Risks: playback-only in visible code; PIO refill relies on estimated FIFO level, so mistakes can underrun or stall. The TX helper writes both channel words to `CHAN0_DATA`, which appears intentional for FIFO push semantics but is non-obvious.
- Study notes: this file mixes control-plane DAI operations with data-plane PCM logic. The RCU comment around `tx_substream` is central to its concurrency model.

## `sources/bpf-next/sound/sound_core.c`
- Purpose: common Linux sound class registration plus legacy OSS soundcore compatibility layer when `CONFIG_SOUND_OSS_CORE` is enabled.
- Important symbols: `sound_class` creates `/dev/snd/*` devnodes except for legacy `SOUND_MAJOR`; OSS path manages `struct sound_unit` chains, `register_sound_*` helpers, and `soundcore_open()` which can request legacy and standard module aliases.
- Dependencies/integration: exports `sound_class` and OSS registration helpers used by old sound drivers/compat layers; initialization is via `subsys_initcall`.
- Risks: OSS support maintains linked lists under a spinlock and has legacy preclaim behavior controlled by `preclaim_oss`; manual minor allocation and alias request sequencing are compatibility baggage.
- Study notes: the file is split cleanly: ALSA/common class support at top, OSS emulation/dispatch below the `#ifdef`.

## `sources/bpf-next/sound/sparc/Kconfig`
- Purpose: SPARC-specific ALSA menu and driver options.
- Important symbols: `SND_SPARC` umbrella plus `SND_SUN_AMD7930`, `SND_SUN_CS4231`, `SND_SUN_DBRI`.
- Dependencies/integration: selects core ALSA subsystems per driver (`SND_PCM`, `SND_TIMER`) and uses `depends on SBUS` where needed.
- Risks: none in-file.
- Study notes: the AMD7930 driver in this subset is mono/8 kHz legacy audio, consistent with the old workstation focus of the menu.

## `sources/bpf-next/sound/sparc/Makefile`
- Purpose: build manifest for SPARC ALSA drivers.
- Important symbols: object bundles for `snd-sun-amd7930`, `snd-sun-cs4231`, and `snd-sun-dbri`.
- Dependencies/integration: one object per module in this subset.
- Risks: none.
- Study notes: straightforward mapping, useful for orienting the SPARC audio subtree.

## `sources/bpf-next/sound/sparc/amd7930.c`
- Purpose: ALSA driver for the AMD7930 audio/ISDN chip as used on Sun SPARC systems, implementing mono 8 kHz playback/capture, mixer controls, and low-level register programming over SBUS-style indirect registers.
- Important symbols: `struct snd_amd7930` stores hardware state, pseudo-DMA pointers, gains, and substream pointers; `amd7930_map` mirrors indirect MAP registers; `__amd7930_update_map()` converts 0-255 software gain to chip coefficients via `gx_coeff`/`ger_coeff`; IRQ handler services B-channel transfers one byte at a time and signals period completion when the current buffer chunk is exhausted.
- Dependencies/integration: uses ALSA card/PCM/control APIs plus platform/SBUS-style I/O (`sbus_readb/sbus_writeb`, `of_ioremap`, `request_irq`). Probe registers one playback and one capture stream and three mixer controls.
- Risks: transfer model is pseudo-DMA/PIO byte feeding in IRQ context, so performance is tightly coupled to interrupt cadence; `snd_pcm_period_elapsed()` is called from the IRQ handler based on `p_left/c_left == 0`, which assumes period size matches full programmed chunking. Capture/playback trigger only supports `START`/`STOP`.
- Study notes: despite the many ISDN-related register definitions, the visible driver uses only the audio path and B-channel interrupt flow. The large constant tables are part of the analog gain programming model, not general DSP data.
