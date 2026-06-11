## `sources/bpf-next/sound/soc/amd/vangogh/vg_chip_offset_byte.h`
Purpose: ACP 5.x/Van Gogh register map header with absolute MMIO addresses for DMA, AXI2AXI ATU, clock/reset, misc, PGFSM, scratch, audio buffer, and I2S/BT TDM blocks. Integration is purely as data for low-level ACP drivers; the main study point is block layout and naming consistency, with risk concentrated in hand-maintained absolute-address macros where a wrong constant silently misprograms hardware.

## `sources/bpf-next/sound/soc/amd/yc/Makefile`
Purpose: Kbuild glue for Yellow Carp audio pieces. It builds the PCI root driver, PDM DMA component, and machine driver under `CONFIG_SND_SOC_AMD_ACP6x` / `CONFIG_SND_SOC_AMD_YC_MACH`; study it as the module composition map rather than runtime logic, with the main risk being config combinations that omit one layer of the stack.

## `sources/bpf-next/sound/soc/amd/yc/acp6x-mach.c`
Purpose: machine driver exposing one DMIC capture link (`acp_yc_pdm_dma.0` CPU/platform to `dmic-codec.0`). Important symbols are `acp6x_card`, the large `yc_acp_quirk_table`, and `acp6x_probe()`, which enables the card via ACPI (`AcpDmicConnected`, `_WOV`) or DMI; it integrates as the board-level child created by the PCI driver. Risks/study notes: the DMI table has duplicate entries, the card object is global mutable state, and `machine` is always `NULL` yet stored as card drvdata, so this file is mostly enablement glue rather than rich machine policy.

## `sources/bpf-next/sound/soc/amd/yc/acp6x-pdm-dma.c`
Purpose: ALSA SoC component/DAI for Yellow Carp PDM capture over the ACP WOV block. Important symbols are the fixed capture hardware profile (`48 kHz`, `S32_LE`, stereo), `pdm_gain` module parameter, DMA/PTE programming in `acp6x_config_dma()`, WOV start/stop helpers, and PM resume/suspend hooks; it depends on `acp6x.h` register definitions plus ALSA/PM runtime, and is the CPU/platform endpoint used by the machine driver. Risks/study notes: capture-only and format/rate-fixed design is intentional but rigid; several helper `direction` parameters are unused; and `acp6x_pdm_dma_open()` allocates `runtime->private_data` but `close()` never frees it, which looks like a leak path worth checking.

## `sources/bpf-next/sound/soc/amd/yc/acp6x.h`
Purpose: shared ACP6x constants, masks, small structs, and MMIO helpers. Important symbols are the ACP/WOV bit definitions, `pdm_dev_data`, `pdm_stream_instance`, `union acp_pdm_dma_count`, and the unusual `acp6x_readl/writel()` wrappers that expect callers to pass `mapped_base + absolute_register_address` and then subtract `ACP6x_PHY_BASE_ADDRESS`; this header binds all Yellow Carp sources together. Main risk: those helpers only work with absolute-offset macros, so mixing in relative offsets would produce bad MMIO accesses.

## `sources/bpf-next/sound/soc/amd/yc/acp6x_chip_offset_byte.h`
Purpose: ACP 6.x absolute register map, including WOV and P1-specific blocks that the Yellow Carp driver actually uses. It is the hardware vocabulary behind `acp6x.h` and downstream code; study focus should be the WOV registers, ATU page-group coverage, and how this layout differs from the Van Gogh header. Risk is the same as any large macro map: silent breakage from stale or mistyped constants.

## `sources/bpf-next/sound/soc/amd/yc/pci-acp6x.c`
Purpose: PCI root driver for Yellow Carp ACP6x that powers the block up, resets it, interprets `ACP_PIN_CONFIG`, creates child platform devices, and services the shared ACP interrupt. Important symbols are `acp6x_init()/deinit()`, `snd_acp6x_probe()`, `acp6x_irq_handler()`, and the `acp6x_dev_data` child-device array; dependencies are PCI, PM runtime, `snd_amd_acp_find_config()`, and the three child drivers. Risks/study notes: child-device creation is gated by magic pin-config values; the IRQ handler assumes `pdev[0]` is meaningful when the PDM interrupt fires; and some strings/comments still say `ACP3x`, suggesting code lineage rather than a clean ACP6x-specific implementation.

## `sources/bpf-next/sound/soc/apple/Kconfig`
Purpose: single config entry for the Apple MCA driver. `CONFIG_SND_SOC_APPLE_MCA` depends on `ARCH_APPLE || COMPILE_TEST` and selects `SND_DMAENGINE_PCM`; integration-wise this is just the feature gate. Study note: runtime dependencies such as OF clocks, DMA, reset, and PM domains are enforced in code/DT, not here.

## `sources/bpf-next/sound/soc/apple/Makefile`
Purpose: Kbuild mapping from `CONFIG_SND_SOC_APPLE_MCA` to `mca.o`. It is purely build glue; the only real study value is confirming there is one monolithic implementation unit.

## `sources/bpf-next/sound/soc/apple/mca.c`
Purpose: full Apple MCA ASoC driver modeling each MCA cluster as a frontend PCM DAI and each I2S port as a backend DAI, with DPCM routing between them. Important symbols are `struct mca_cluster`, `struct mca_data`, FE/BE ops, `mca_configure_serdes()`, DMAengine PCM helpers, and `apple_mca_probe()` which derives cluster count from MMIO span and dynamically allocates `2 * nclusters` DAIs; dependencies include OF DMA, clocks, reset, PM domains, regmap-style raw MMIO, and ASoC DPCM. Risks/study notes: there are several hardware-magic bits (`SERDES_CONF_UNK*`, TODO on DMA adapter semantics), compile-time `USE_RXB_FOR_CAPTURE` changes behavior materially, backend routing assumes one FE per BE, and concurrency/power/clock sequencing is sophisticated enough that this file deserves control-flow tracing before modification.

## `sources/bpf-next/sound/soc/atmel/Kconfig`
Purpose: configuration matrix for Atmel/Microchip ASoC platform and machine drivers. Important items are the hidden helper symbols (`SND_ATMEL_SOC_PDC`, `SND_ATMEL_SOC_DMA`, `SND_ATMEL_SOC_SSC`) and the visible feature toggles for SSC, CLASSD, PDMIC, I2S, WM8904, WM8731, MCC, SPDIF, and PDMC; it integrates by selecting the lower layers required by each board/platform driver. Study note: the split between SSC core and PDC/DMA backends makes dependency resolution non-obvious.

## `sources/bpf-next/sound/soc/atmel/Makefile`
Purpose: Kbuild composition for Atmel platform drivers and machine drivers. Important detail is the conditional rule ensuring PDC/DMA helper objects are built when `SND_ATMEL_SOC_SSC` is built-in, plus the mapping from config symbols to modules; this file is the link-time topology map for the Atmel subtree. Risk: config/module interactions are subtle because helper symbols are bools while several consumers are tristates.

## `sources/bpf-next/sound/soc/atmel/atmel-classd.c`
Purpose: self-contained ASoC driver for the Atmel Class D amplifier, combining CPU DAI, DMAengine PCM, controls, and a dummy-codec card. Important symbols are DT parsing in `atmel_classd_dt_init()`, the playback-only DMA config, mixer controls/EQ enums, sample-rate-to-clock table, and the component probe that programs PWM/non-overlap bits; dependencies are clocks, regmap, DMAengine PCM, and dummy-codec ASoC wiring. Risks/study notes: `hw_params()` chooses the closest supported sample-rate profile instead of requiring an exact match, so the effective clocking policy is forgiving but opaque.

## `sources/bpf-next/sound/soc/atmel/atmel-classd.h`
Purpose: register and bitfield definitions for the Class D block. It is a straight companion header for `atmel-classd.c`; study it as the meaning of `CLASSD_MR`, `CLASSD_INTPMR`, mute/gain/EQ fields, and DMA target register `CLASSD_THR`. Main risk is purely maintenance: all encoding is manual macro math.

## `sources/bpf-next/sound/soc/atmel/atmel-i2s.c`
Purpose: Atmel I2S controller DAI plus DMAengine PCM registration. Important symbols are the register map, `gck_params[]` clock table, `atmel_i2s_hw_params()` format/master/slave handling, `atmel_i2s_switch_mck_generator()`, interrupt reporting for RX overrun/TX underrun, and optional SoC-specific `mck_init()` capability; dependencies are regmap, clocks, IRQs, OF, and DMAengine PCM. Risks/study notes: despite extensive register definitions, the runtime path only supports `SND_SOC_DAIFMT_I2S`; master-clock generation uses nearest clock-table matches; and `clk_use_no` is a manual refcount that merits scrutiny on error paths.

## `sources/bpf-next/sound/soc/atmel/atmel-pcm-dma.c`
Purpose: DMAengine-based PCM helper for SSC-backed Atmel DAIs. Important symbols are `atmel_pcm_dma_hardware`, `atmel_pcm_configure_dma()`, the overrun/underrun-only `atmel_pcm_dma_irq()`, and exported `atmel_pcm_dma_platform_register()`; it depends on `atmel-pcm.h`, `linux/atmel-ssc.h`, and `snd_dmaengine_pcm`. Integration role is purely as the DMA backend selected by `atmel_ssc_dai.c` when the SSC platform says `use_dma`.

## `sources/bpf-next/sound/soc/atmel/atmel-pcm-pdc.c`
Purpose: legacy PDC-based PCM engine for SSC devices without DMAengine usage. Important symbols are `struct atmel_runtime_data`, the ISR that refills current/next PDC descriptors, and the component ops that program `xpr/xcr/xnpr/xncr`; it integrates as the alternate backend used by `atmel_ssc_dai.c`. Risks/study notes: there is a global static `count` inside the IRQ path, pointer wrap/period chaining is hand-managed, and this file is much more stateful than the DMAengine variant.

## `sources/bpf-next/sound/soc/atmel/atmel-pcm.h`
Purpose: shared contract between SSC DAI code and the PDC/DMA PCM backends. Important symbols are `struct atmel_pdc_regs`, `struct atmel_ssc_mask`, `struct atmel_pcm_dma_params`, raw `ssc_readx/writex` macros, and the conditional registration stubs; integration-wise this is the narrow ABI for passing SSC register layout, error masks, and DMA callbacks across files. Study note: it deliberately exposes low-level raw register access and callback wiring rather than hiding them behind helpers.

## `sources/bpf-next/sound/soc/atmel/atmel-pdmic.c`
Purpose: self-contained PDM microphone capture driver with DT-based mic constraints, DMAengine PCM, software gain/filter controls, and a dummy-codec sound card. Important symbols are the DT parser, huge `mic_gain_table`, `atmel_pdmic_cpu_dai_hw_params()` clock/prescaler calculation, overrun ISR, and `atmel_pdmic_get_sample_rate()` which derives supported rates from clock rates and mic min/max frequency; dependencies are regmap, clocks, IRQs, DMAengine PCM, and `atmel-pdmic.h`. Risks/study notes: probe mutates the global static `atmel_pdmic_cpu_dai.capture.rate_min/rate_max`, so multi-instance behavior would share mutable limits.

## `sources/bpf-next/sound/soc/atmel/atmel-pdmic.h`
Purpose: register/bit definitions for the PDMIC block, including enable, clock source/prescaler, capture-data register, overrun interrupt, and DSP gain/offset/filter fields. It is the companion header for `atmel-pdmic.c`; the main study value is field meaning, especially `DSPR0/DSPR1` gain and offset encoding. Risk is again manual macro maintenance.

## `sources/bpf-next/sound/soc/atmel/atmel_ssc_dai.c`
Purpose: core Atmel SSC CPU-DAI implementation shared by multiple board drivers, with either PDC or DMAengine PCM backend registration. Important symbols are the static per-controller tables (`ssc_dma_params`, `ssc_info`), the shared IRQ dispatcher, clock/rate rule logic, `atmel_ssc_hw_params()` register synthesis for I2S/Left-J/DSP_A, and exported `atmel_ssc_set_audio()/put_audio()`; dependencies are the SSC framework plus `atmel-pcm.*`. Risks/study notes: it relies on global mutable state indexed by SSC id, mixes auto-derived and forced clock dividers, and only supports a narrow subset of DAI formats, so changes here can affect many machine drivers.

## `sources/bpf-next/sound/soc/atmel/atmel_ssc_dai.h`
Purpose: public header for the SSC ASoC layer. Important symbols are divider ids (`ATMEL_SSC_CMR_DIV`, `*_PERIOD`), direction masks, missing SSC field-value constants, `struct atmel_ssc_state`, and `struct atmel_ssc_info`; it defines the shared data model that `atmel_ssc_dai.c` and machine drivers use. Study note: many fields are intentionally small (`unsigned short`), reflecting assumptions about hardware ranges and shared global storage.

## `sources/bpf-next/sound/soc/atmel/atmel_wm8904.c`
Purpose: board-level machine driver pairing an Atmel SSC controller with a WM8904 codec. Important symbols are the DAPM widgets, `atmel_asoc_wm8904_hw_params()` which drives the codec FLL from `32768 Hz` to `256 * fs`, the single DAI link configured for I2S/NB_NF/CBP_CFP, and DT parsing of model/routing/SSC/codec phandles; it integrates by calling `atmel_ssc_set_audio()` before registering the card. Risks/study notes: the card and dai_link are global statics, and remove uses `platform_get_drvdata()` even probe never sets it explicitly, so lifecycle assumptions should be checked before refactoring.
