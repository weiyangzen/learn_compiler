## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-ssp-common.c`
Purpose: shared Intel ASoC helper for mapping ACPI-discovered codecs/amps to internal `enum snd_soc_acpi_intel_codec` values, human-readable names, and topology suffixes.

Important symbols/configuration: `struct codec_map`, `CODEC_MAP_ENTRY`, the `codecs[]` and `amps[]` tables, and exported helpers `snd_soc_acpi_intel_detect_codec_type()`, `snd_soc_acpi_intel_detect_amp_type()`, `snd_soc_acpi_intel_get_codec_name()`, `snd_soc_acpi_intel_get_codec_tplg_suffix()`, `snd_soc_acpi_intel_get_amp_tplg_suffix()`.

Dependencies/integration: relies on ACPI HID macros and enum values from `sound/soc-acpi-intel-ssp-common.h`, plus `acpi_dev_present()` from the ACPI core. Machine drivers use this to choose runtime topology fragments and machine driver variants.

Risks/study notes: detection is first-match wins, so table order is policy; the comment about “monolithic components” in `amps[]` explains why shared codec/amp parts must be placed last. `get_codec_tplg_suffix()` only searches `codecs[]`, while amp suffix lookup is separate.

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-tgl-match.c`
Purpose: Tiger Lake machine-description database for Intel ASoC/SOF, covering ACPI codec matching and SoundWire link/ADR topologies.

Important symbols/configuration: many `snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, and `snd_soc_acpi_link_adr` definitions encode concrete codec layouts; exported arrays `snd_soc_acpi_intel_tgl_machines[]` and `snd_soc_acpi_intel_tgl_sdw_machines[]` are the main selection tables. `comp_ids`, `link_mask`, `drv_name`, `sof_tplg_filename`, and `tplg_quirk_mask` are the fields that drive matching.

Dependencies/integration: depends on `sound/soc-acpi.h`, Intel match headers, SSP-common codec HIDs, and the SoundWire mockup table header. These tables are consumed by Intel board/machine matching logic to bind the right machine driver and topology for a firmware-described platform.

Risks/study notes: ordering matters heavily because several entries overlap by `link_mask` and rely on detailed ADR matching to disambiguate. Comments show BIOS quirks where all links are enabled, forcing fallback entries with the same mask. The file is essentially policy data; correctness depends on exact ADR literals, endpoint aggregation metadata, and topology filename alignment.

## `sources/bpf-next/sound/soc/intel/common/soc-intel-quirks.h`
Purpose: small shared quirk-detection header, mainly for Bay Trail CR vs non-CR platform detection.

Important symbols/configuration: inline `soc_intel_is_byt_cr(struct platform_device *pdev)`; conditional compilation under `IS_REACHABLE(CONFIG_IOSF_MBI)`; DMI override table `force_bytcr_table`.

Dependencies/integration: pulls in x86 SoC helpers, DMI, IOSF MBI access, and platform IRQ resource lookup. It is meant to be included by both SST and SOF-side Intel audio code.

Risks/study notes: detection stacks multiple heuristics: SoC family check, DMI force list, PMC BIOS_CONFIG bits, then IRQ-resource fallback. The last fallback intentionally treats some single-IRQ systems as CR even if hardware probing is inconclusive, so this is compatibility-biased logic rather than strict identification.

## `sources/bpf-next/sound/soc/intel/common/sof-function-topology-lib.c`
Purpose: builds a list of per-function SOF topology files for Intel SoundWire cards by inspecting active DAI links on a `snd_soc_card`.

Important symbols/configuration: local `enum tplg_device_id`, `SDCA_DEVICE_MASK`, and exported `sof_sdw_get_tplg_files()`. It parses `mach->sof_tplg_filename` for the platform prefix, classifies DAI links by name substring (`SimpleJack`, `SmartAmp`, `SmartMic`, `dmic`, `iDisp`), synthesizes filenames, and verifies they exist with `firmware_request_nowarn()`.

Dependencies/integration: depends on ASoC card/link iteration, `snd_soc_acpi_mach` and `mach_params`, and firmware loading. Intended to support “separated topology” deployments where a single machine description is assembled from multiple sub-topologies.

Risks/study notes: classification is string-based, so naming drift in DAI links breaks topology discovery. Unsupported links return `0` unless `best_effort` is set, which means failure can look like “no separated topology available” rather than an error. The `sscanf("sof-%3s-*.tplg", ...)` pattern is strict and only keeps a 3-char platform token.

## `sources/bpf-next/sound/soc/intel/common/sof-function-topology-lib.h`
Purpose: public declaration for the separated-topology helper.

Important symbols/configuration: single prototype `sof_sdw_get_tplg_files(...)`.

Dependencies/integration: consumers need `struct snd_soc_card` and `struct snd_soc_acpi_mach` from included ASoC headers elsewhere. Header guard name still references “GET_TPLG”, matching the feature rather than the filename.

Risks/study notes: header provides no local includes, so it assumes including C units already have the necessary type declarations in scope.

## `sources/bpf-next/sound/soc/intel/keembay/Makefile`
Purpose: Kbuild glue for the KeemBay ASoC platform driver.

Important symbols/configuration: `snd-soc-kmb_platform-y := kmb_platform.o` and `obj-$(CONFIG_SND_SOC_INTEL_KEEMBAY) += snd-soc-kmb_platform.o`.

Dependencies/integration: ties the directory to `CONFIG_SND_SOC_INTEL_KEEMBAY`.

Risks/study notes: only one object is built; all hardware interface and PCM logic live in `kmb_platform.c`.

## `sources/bpf-next/sound/soc/intel/keembay/kmb_platform.c`
Purpose: Intel KeemBay I2S/TDM/HDMI ASoC platform/CPU-DAI driver, supporting both PIO and DMA transfer modes.

Important symbols/configuration: `kmb_pcm_hardware`; PIO data movers `kmb_pcm_tx_fn()`, `kmb_pcm_rx_fn()`, and HDMI-specific `hdmi_reformat_iec958()`; DAI ops such as `kmb_set_dai_fmt()`, `kmb_dai_hw_params()`, `kmb_dai_trigger()`; platform probe `kmb_plat_dai_probe()`. Three DAI descriptors are exposed via OF match data: `intel_kmb_i2s_dai`, `intel_kmb_hdmi_dai`, `intel_kmb_tdm_dai`.

Dependencies/integration: relies on register definitions/driver state in `kmb_platform.h`, Linux clock, DMAengine, IRQ, OF matching, and ASoC component/DAI APIs. The probe selects PIO if no `dmas` property exists, otherwise it registers generic DMAengine PCM and only the CPU DAI component.

Risks/study notes: master/slave clocking rules are strict and asymmetric: multichannel audio rejects clock-provider mode, while 2-channel mode requires it. IRQ/PIO paths update `tx_ptr`/`rx_ptr` via `cmpxchg`, but there is still subtle concurrency between ISR and ALSA control flow. HDMI IEC958 handling rewrites the user buffer in place before transmission.

## `sources/bpf-next/sound/soc/intel/keembay/kmb_platform.h`
Purpose: register map, bit definitions, and driver-private structs for the KeemBay audio driver.

Important symbols/configuration: register offsets like `IER`, `TER(x)`, `I2S_DMACR`, bit helpers such as `ISR_TXFE`, `CLOCK_PROVIDER_MODE`, `COMP1_FIFO_DEPTH(r)`, plus `struct i2s_clk_config_data` and `struct kmb_i2s_info`.

Dependencies/integration: consumed entirely by `kmb_platform.c`. DMAengine fields are embedded directly in `struct kmb_i2s_info`.

Risks/study notes: the header codifies the hardware contract, including fixed maxima like `MAX_ISR = 4` and multichannel capability constants. `kmb_i2s_info` mixes clocking, DMA, and PIO state, so lifecycle bugs in the C file tend to surface through this shared state object.

## `sources/bpf-next/sound/soc/jz4740/Kconfig`
Purpose: Kconfig entry for the Ingenic JZ4740-family I2S driver.

Important symbols/configuration: `CONFIG_SND_JZ4740_SOC_I2S`, dependencies on `MIPS || COMPILE_TEST` and `HAS_IOMEM`, selects `REGMAP_MMIO` and `SND_SOC_GENERIC_DMAENGINE_PCM`.

Dependencies/integration: enables the single driver object built in this directory.

Risks/study notes: wording is board-oriented, but the driver later supports multiple related Ingenic SoCs through OF matching.

## `sources/bpf-next/sound/soc/jz4740/Makefile`
Purpose: Kbuild rules for the Ingenic JZ4740 I2S driver.

Important symbols/configuration: `snd-soc-jz4740-i2s-y := jz4740-i2s.o` and `obj-$(CONFIG_SND_JZ4740_SOC_I2S) += snd-soc-jz4740-i2s.o`.

Dependencies/integration: straightforward single-object module.

Risks/study notes: no machine drivers are present in this subset; this directory is just the CPU/platform side.

## `sources/bpf-next/sound/soc/jz4740/jz4740-i2s.c`
Purpose: generic Ingenic JZ47xx/X1000 I2S controller driver, using regmap fields to abstract SoC register-layout differences.

Important symbols/configuration: `struct i2s_soc_info` describes per-SoC field layout and FIFO-flush behavior; main runtime state is `struct jz4740_i2s`. Core ops are `jz4740_i2s_startup()/shutdown()/trigger()/set_fmt()/hw_params()`, divider helper `jz4740_i2s_get_i2sdiv()`, and platform probe `jz4740_i2s_dev_probe()`. Different compatible strings map to different `i2s_soc_info` instances and, in some cases, different DAI descriptors.

Dependencies/integration: depends on clocks, regmap/regmap_field, DMAengine PCM, platform resources, and OF matching. The component driver owns init/suspend/resume, while the DAI driver manages format, clock divider, DMA data, and stream enable.

Risks/study notes: divider selection rejects rates with >=5% error, so clock tree correctness determines supported sample rates in master mode. FIFO flush semantics differ by SoC and are explicitly guarded to avoid disturbing an already-active paired stream. Playback supports mono by duplicating to stereo; capture is fixed at stereo in the exposed DAI definitions.

## `sources/bpf-next/sound/soc/kirkwood/Kconfig`
Purpose: Kconfig for Marvell Kirkwood/Dove/Armada audio support and one specific Armada 370 DB machine driver.

Important symbols/configuration: `CONFIG_SND_KIRKWOOD_SOC` and `CONFIG_SND_KIRKWOOD_SOC_ARMADA370_DB`; the machine driver selects `SND_SOC_CS42L51` and `SND_SOC_SPDIF`.

Dependencies/integration: base SoC driver requires appropriate Marvell architecture configs or `COMPILE_TEST`; board driver layers on top.

Risks/study notes: the split between controller support and the Armada 370 DB card driver mirrors classic ASoC CPU-vs-machine separation.

## `sources/bpf-next/sound/soc/kirkwood/Makefile`
Purpose: Kbuild rules for the Kirkwood audio controller and Armada 370 DB machine driver.

Important symbols/configuration: `snd-soc-kirkwood-y := kirkwood-dma.o kirkwood-i2s.o`; `snd-soc-armada-370-db-y := armada-370-db.o`.

Dependencies/integration: `snd-soc-kirkwood.o` combines the DMA component and CPU DAI logic into one module.

Risks/study notes: unlike some newer drivers, the PCM component and CPU DAI are tightly coupled into a single SoC module.

## `sources/bpf-next/sound/soc/kirkwood/armada-370-db.c`
Purpose: simple board-specific machine driver wiring Armada 370 DB to an analog CS42L51 path plus SPDIF in/out.

Important symbols/configuration: `a370db_hw_params()` selects codec MCLK based on sample rate; `a370db_dai[]` defines three links (`CS42L51`, `S/PDIF out`, `S/PDIF in`); `a370db` card provides DAPM widgets/routes. Probe resolves DT phandles `marvell,audio-controller` and `marvell,audio-codec`.

Dependencies/integration: depends on the Kirkwood CPU DAI names (`i2s`, `spdif`) and CS42L51/DIT/DIR codec DAIs. It registers as a standard ASoC card via DT compatible `marvell,a370db-audio`.

Risks/study notes: DAPM routes include `AIN1L` twice, which looks like a likely typo where one route may have intended `AIN1R`. Clock selection only handles 44.1/48/96 kHz explicitly and defaults unknown rates to 44.1 kHz-family MCLK.

## `sources/bpf-next/sound/soc/kirkwood/kirkwood-dma.c`
Purpose: PCM/DMA component for Kirkwood-family audio, handling runtime constraints, DMA window setup, IRQ-driven period elapsed, and managed buffer allocation.

Important symbols/configuration: `struct kirkwood_dma_data` is retrieved from the CPU DAI; `kirkwood_dma_irq()` handles byte-count interrupts and error causes; `kirkwood_dma_conf_mbus_windows()` programs DRAM windows; component callbacks include `open`, `close`, `hw_params`, `prepare`, `pointer`, and `pcm_new`. Exported component descriptor is `kirkwood_soc_component`.

Dependencies/integration: depends on MMIO register definitions from `kirkwood.h`, Marvell MBUS DRAM info, and ALSA PCM/component APIs. The CPU DAI driver stores the shared private state used here.

Risks/study notes: MBUS window setup uses a less-than comparison on upper address bits and writes the last matching chip-select, so address-decoding assumptions matter. IRQs are requested lazily on first open and freed after the last stream closes. The pointer comes from hardware byte counters, so wrap behavior relies on ALSA’s normal ring-buffer interpretation.

## `sources/bpf-next/sound/soc/kirkwood/kirkwood-i2s.c`
Purpose: CPU DAI driver for Kirkwood/Dove/Armada audio, covering I2S/SPDIF format, internal DCO or external-clock rate programming, and Armada 38x-specific PLL quirks.

Important symbols/configuration: `armada_38x_i2s_init_quirk()` and `armada_38x_set_pll()` handle Armada 38x extras; `kirkwood_i2s_set_fmt()`, `kirkwood_i2s_hw_params()`, and stream-specific trigger helpers program controller registers; DAI tables `kirkwood_i2s_dai[]` and `kirkwood_i2s_dai_extclk[]` expose fixed-rate vs continuous-rate capability depending on external clock presence. `kirkwood_i2s_dev_probe()` assembles the private state and registers the component plus two DAIs.

Dependencies/integration: shares `struct kirkwood_dma_data` and register definitions with `kirkwood-dma.c`/`kirkwood.h`, uses OF/platform data, clocks, and ASoC registration. The paired PCM component is `kirkwood_soc_component`.

Risks/study notes: playback and record control registers are mutated separately, but sample size must remain consistent across I2S and play/rec control blocks. Probe may enable an external clock permanently until remove. The `kirkwood_i2s_init()` “magic” write to `0x1200` is undocumented here and likely hardware bring-up sequencing.

## `sources/bpf-next/sound/soc/kirkwood/kirkwood.h`
Purpose: shared register definitions, constants, and private-state struct for the Kirkwood audio stack.

Important symbols/configuration: play/record control registers, DCO/clock control, interrupt bits, I2S format/size masks, buffer limits, and `struct kirkwood_dma_data`.

Dependencies/integration: included by both `kirkwood-dma.c` and `kirkwood-i2s.c`.

Risks/study notes: many values encode hardware-specific semantics that the C files depend on directly; e.g. enable masks combine I2S and SPDIF bits, and `KIRKWOOD_AUDIO_BUF_MAX` drives DMA constraints.

## `sources/bpf-next/sound/soc/loongson/Kconfig`
Purpose: Kconfig menu for Loongson sound card, I2S PCI/platform controllers, and Loongson1 AC97.

Important symbols/configuration: `CONFIG_SND_SOC_LOONGSON_CARD`, `CONFIG_SND_SOC_LOONGSON_I2S_PCI`, `CONFIG_SND_SOC_LOONGSON_I2S_PLATFORM`, and `CONFIG_SND_LOONGSON1_AC97`; the options select regmap and generic DMAengine pieces as needed.

Dependencies/integration: separates machine driver, PCI I2S controller, OF/platform I2S controller, and legacy AC97 controller into distinct modules.

Risks/study notes: `SND_SOC_LOONGSON_CARD` auto-selects one controller or the other based on build environment (`PCI` vs `OF`), so card support assumes an appropriate transport layer exists.

## `sources/bpf-next/sound/soc/loongson/Makefile`
Purpose: Kbuild rules for Loongson card, I2S core, transport-specific frontends, DMA component, and AC97 controller.

Important symbols/configuration: PCI build combines `loongson_i2s_pci.o loongson_dma.o`; platform build uses `loongson_i2s_plat.o`; both also link shared `loongson_i2s.o`. Machine driver `snd-soc-loongson-card.o` and `loongson1_ac97.o` are separate targets.

Dependencies/integration: reveals architectural split between shared controller logic and bus-specific wrappers.

Risks/study notes: `snd-soc-loongson-i2s.o` is built in both PCI and platform configurations, so symbol exports from `loongson_i2s.c` are central.

## `sources/bpf-next/sound/soc/loongson/loongson1_ac97.c`
Purpose: Loongson-1 AC97 controller driver with direct AC97 bus ops and DMAengine-backed PCM.

Important symbols/configuration: register/bit definitions for controller, global `ls1x_ac97`, AC97 bus callbacks `ls1x_ac97_reset/write/read/init`, DAI callbacks `ls1x_ac97_hw_params()` and `ls1x_ac97_dai_probe()`, plus suspend/resume hooks. Probe maps controller registers and TX/RX DMA resources, registers DMAengine PCM and the DAI, then installs AC97 ops via `snd_soc_set_ac97_ops()`.

Dependencies/integration: uses regmap for controller access, DMA resource mapping for data engines, ALSA AC97 bus APIs, and a platform-device DT match `loongson,ls1b-ac97`. The controller is globally singleton in this implementation.

Risks/study notes: the global `ls1x_ac97` pointer makes the driver effectively single-instance and couples AC97 bus ops to the most recently probed device. Probe logs errors from registration but still continues in places because return values from `dev_err_probe()` are not returned immediately. `ls1x_ac97_read()` returns `ret` on timeout even though the function type is `unsigned short`, so negative errors get truncated.

## `sources/bpf-next/sound/soc/loongson/loongson_card.c`
Purpose: generic Loongson machine driver that binds one CPU I2S DAI to a firmware-described codec for either ACPI or DT systems.

Important symbols/configuration: `struct loongson_card_data` with `mclk_fs`; `loongson_card_hw_params()` sets CPU and codec sysclk to `mclk_fs * rate`; parsing paths `loongson_card_parse_acpi()` and `loongson_card_parse_of()` populate `loongson_dai_links[]`. The single link uses `loongson-i2s` and reads `model`, `mclk-fs`, `cpu`, and `codec` properties.

Dependencies/integration: depends on the shared Loongson CPU DAI name, generic ASoC card parsing helpers, ACPI property reference lookup, and OF DAI-link component extraction. This is the board-level piece on top of `loongson_i2s_*`.

Risks/study notes: `codec_name` is a global static buffer, so multi-card scenarios would race or overwrite each other. Probe treats missing `mclk-fs` as fatal rather than optional. ACPI parsing derives codec device name as `i2c-%s`, so firmware naming has to match Linux I2C device naming.

## `sources/bpf-next/sound/soc/loongson/loongson_dma.c`
Purpose: custom PCM/DMA component for the PCI Loongson I2S controller, using a hardware descriptor ring programmed from ALSA periods.

Important symbols/configuration: `struct loongson_dma_desc` matches hardware DMA descriptors; runtime state lives in `struct loongson_runtime_data`; `dma_desc_save()` snapshots current descriptor position; callbacks implement `trigger`, `hw_params`, `pointer`, `open/close`, `mmap`, and `pcm_new`. Exported component is `loongson_i2s_component`.

Dependencies/integration: depends on `struct loongson_dma_data` from `loongson_i2s.h`, IRQs supplied by the PCI wrapper, and the shared CPU DAI storing DMA data via `snd_soc_dai_get_dma_data()`. It is only linked into the PCI build.

Risks/study notes: descriptor count is capped by a single page of coherent memory; period count therefore depends on descriptor size rather than a hardware-reported limit. Several operations busy-wait on DMA control bits with `udelay()`. `pcm_new()` requests IRQs per substream/device slot, which assumes stable stream layout at component creation time.

## `sources/bpf-next/sound/soc/loongson/loongson_dma.h`
Purpose: minimal header exposing the Loongson PCI DMA component.

Important symbols/configuration: declaration of `extern const struct snd_soc_component_driver loongson_i2s_component`.

Dependencies/integration: used by the PCI transport driver.

Risks/study notes: name overlaps conceptually with the platform I2S component, but only the PCI path includes this header.

## `sources/bpf-next/sound/soc/loongson/loongson_i2s.c`
Purpose: shared Loongson I2S CPU-DAI logic used by both PCI and platform transport drivers.

Important symbols/configuration: core callbacks `loongson_i2s_trigger()`, `loongson_i2s_hw_params()`, `loongson_i2s_set_dai_sysclk()`, `loongson_i2s_set_fmt()`, and clock-ready polling helpers `loongson_i2s_enable_mclk()/enable_bclk()`. `loongson_i2s_dai` is exported, as are PM callbacks `loongson_i2s_pm`.

Dependencies/integration: expects `struct loongson_i2s` to be initialized by `loongson_i2s_pci.c` or `loongson_i2s_plat.c`, including `regmap`, `clk_rate`, revision ID, and embedded DMA data. Uses regcache-only suspend/resume rather than explicit hardware reinit.

Risks/study notes: `hw_params()` has revision-specific register packing, including fractional MCLK ratio programming only for rev 1. `set_fmt()` only accepts `I2S` and `RIGHT_J`; other formats are rejected. Enabling MCLK/BCLK mostly warns on timeout rather than failing, so later stream issues may be deferred.

## `sources/bpf-next/sound/soc/loongson/loongson_i2s.h`
Purpose: common register definitions and shared state structures for Loongson I2S.

Important symbols/configuration: register offsets `LS_I2S_*`, control bits `I2S_CTRL_*`, driver name `LS_I2S_DRVNAME`, `struct loongson_dma_data`, and `struct loongson_i2s`.

Dependencies/integration: used by the shared I2S code plus both PCI and platform wrappers; unions let the same struct hold either generic DMAengine DAI data or custom PCI-DMA metadata.

Risks/study notes: the union design is central to the split implementation: PCI uses `tx_dma_data/rx_dma_data`, platform uses `playback_dma_data/capture_dma_data`. Misinterpreting which transport is active would corrupt field usage.

## `sources/bpf-next/sound/soc/loongson/loongson_i2s_pci.c`
Purpose: PCI wrapper for the Loongson I2S controller, pairing the shared CPU DAI with the custom descriptor-based DMA component.

Important symbols/configuration: regmap access policies `loongson_i2s_wr_reg()/rd_reg()/volatile_reg()`, `loongson_i2s_regmap_config`, and `loongson_i2s_pci_probe()`. Probe maps BAR0, initializes `struct loongson_i2s`, sets up TX/RX DMA order registers and IRQs from firmware names `"tx"`/`"rx"`, reads `clock-frequency`, optionally resets rev 1 hardware, and registers `loongson_i2s_component` with `loongson_i2s_dai`.

Dependencies/integration: depends on PCI, the shared I2S core, and the custom DMA component from `loongson_dma.c`. The device ID is `PCI_VENDOR_ID_LOONGSON, 0x7a27`.

Risks/study notes: it enables a 64-bit DMA mask unconditionally and does not check the return value. The regmap marks config/control/data registers volatile, so suspend/resume relies on the shared regcache flow to restore them. No explicit runtime PM is present beyond sleep ops.

## `sources/bpf-next/sound/soc/loongson/loongson_i2s_plat.c`
Purpose: platform-device wrapper for Loongson I2S on SoCs using generic DMAengine PCM rather than the custom PCI DMA block.

Important symbols/configuration: local PCM hardware and `snd_dmaengine_pcm_config`, APB DMA routing helper `loongson_i2s_apbdma_config()`, `loongson_pcm_open()` constraint tweaks, and `loongson_i2s_plat_probe()`. Probe configures DMA mux registers, maps controller MMIO, initializes generic DMA addresses/burst sizes, enables the input clock, then registers the shared CPU DAI and DMAengine PCM.

Dependencies/integration: uses `loongson_i2s.h`, generic DMAengine PCM, DT compatible `loongson,ls2k1000-i2s`, and the shared PM ops from `loongson_i2s.c`.

Risks/study notes: it renames the device to `loongson-i2s`, which affects component/platform matching by name. DMA mux programming is hard-coded to channels 2 and 3 via bit offsets, so board integration depends on that fixed APB DMA layout.

## `sources/bpf-next/sound/soc/mediatek/Kconfig`
Purpose: top-level Kconfig menu for MediaTek ASoC platforms, machine drivers, and the Bluetooth SCO CVSD block.

Important symbols/configuration: umbrella `CONFIG_SND_SOC_MEDIATEK` plus many SoC-specific controller options and machine-driver options that select codecs/PMICs. `CONFIG_SND_SOC_MTK_BTCVSD` separately enables the BT SCO driver.

Dependencies/integration: most SoC entries `select SND_SOC_MEDIATEK`, which pulls in common code under `common/`.

Risks/study notes: this menu expresses a large amount of policy about board combinations and codec dependencies; the common code in this subset is the substrate those machine/platform drivers build on.

## `sources/bpf-next/sound/soc/mediatek/Makefile`
Purpose: Kbuild dispatch for MediaTek common code and per-SoC subdirectories.

Important symbols/configuration: `obj-$(CONFIG_SND_SOC_MEDIATEK) += common/` plus one line per SoC family directory.

Dependencies/integration: centralizes which subtrees participate for each config.

Risks/study notes: `common/` is always built when any MediaTek ASoC platform support is selected.

## `sources/bpf-next/sound/soc/mediatek/common/Makefile`
Purpose: Kbuild rules for shared MediaTek audio infrastructure.

Important symbols/configuration: `snd-soc-mtk-common-y := mtk-afe-platform-driver.o mtk-afe-fe-dai.o mtk-dsp-sof-common.o mtk-soundcard-driver.o` plus `mtk-dai-adda-common.o`; `mtk-btcvsd.o` is separate under `CONFIG_SND_SOC_MTK_BTCVSD`.

Dependencies/integration: defines the shared library-like object linked by SoC-specific MediaTek audio drivers.

Risks/study notes: the common object bundles both low-level FE/memif helpers and higher-level sound-card/SOF glue, so consumers get a broad API surface from one config.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-fe-dai.c`
Purpose: shared FE DAI operations for MediaTek AFE memifs, covering buffer programming, dynamic IRQ assignment, stream start/stop, and component suspend/resume register backup.

Important symbols/configuration: exported helpers `mtk_afe_fe_startup()`, `shutdown()`, `hw_params()`, `hw_free()`, `prepare()`, `trigger()`, plus `mtk_dynamic_irq_acquire()/release()` and memif programming helpers `mtk_memif_set_*`. `mtk_afe_suspend()/resume()` handle manual register backup around runtime suspend callbacks.

Dependencies/integration: centered on `struct mtk_base_afe`, `struct mtk_base_afe_memif`, and `struct mtk_base_afe_irq` from `mtk-base-afe.h`; relies on SoC-specific callbacks like `memif_fs`, `irq_fs`, `request_dram_resource`, `runtime_suspend`, and register layout inside each memif/irq descriptor. Exported `mtk_afe_fe_ops` is the standard DAI ops table reused by platform drivers.

Risks/study notes: helper wrappers silently no-op for negative register IDs, which simplifies SoC variance but can hide configuration mistakes. Startup dynamically allocates IRQs unless `const_irq` is used; leaks or mismatches in shutdown would strand scarce IRQ slots. Format handling distinguishes true 32-bit support from 24-bit-in-32-bit aligned modes.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-fe-dai.h`
Purpose: public declarations for the MediaTek FE DAI and memif helper layer.

Important symbols/configuration: prototypes for `mtk_afe_fe_*`, dynamic IRQ helpers, suspend/resume helpers, and memif programming functions; exports `mtk_afe_fe_ops`.

Dependencies/integration: included by MediaTek SoC-specific AFE implementations.

Risks/study notes: the API surface is intentionally broad; most SoC drivers will depend on both the DAI ops table and several direct memif helpers.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-platform-driver.c`
Purpose: shared MediaTek PCM platform component and sub-DAI aggregation utilities.

Important symbols/configuration: `mtk_afe_combine_sub_dai()` flattens a linked list of sub-DAI providers into one `afe->dai_drivers` array; `mtk_afe_add_sub_dai_control()` installs controls/widgets/routes; `mtk_afe_pcm_pointer()` reads memif base/current registers to derive ALSA position; `mtk_afe_pcm_new()` allocates managed DMA buffers. Exported component is `mtk_afe_pcm_platform`.

Dependencies/integration: depends on `struct mtk_base_afe` and its sub-dai list, memif metadata, and the regmap-backed memif register layout. Intended to be registered by SoC AFE drivers as the PCM platform component named `AFE_PCM_NAME`.

Risks/study notes: `mtk_afe_pcm_pointer()` logs errors and returns zero if base/current registers read as zero, so hw pointer glitches collapse to silence from ALSA’s perspective. The component probe only adds sub-DAI widgets/routes if `sub_dais` was initialized, allowing minimal configurations.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-platform-driver.h`
Purpose: public declarations for the MediaTek PCM platform component and DAI aggregation helpers.

Important symbols/configuration: `AFE_PCM_NAME`, `mtk_afe_pcm_platform`, and prototypes for `mtk_afe_pcm_pointer()`, `mtk_afe_pcm_new()`, `mtk_afe_combine_sub_dai()`, `mtk_afe_add_sub_dai_control()`.

Dependencies/integration: included by MediaTek SoC platform drivers.

Risks/study notes: the `AFE_PCM_NAME` constant is later used for component lookup in other common code.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-base-afe.h`
Purpose: foundational data model for MediaTek AFE drivers.

Important symbols/configuration: `struct mtk_base_memif_data`, `struct mtk_base_irq_data`, `struct mtk_base_afe`, `struct mtk_base_afe_memif`, `struct mtk_base_afe_irq`, and `struct mtk_base_afe_dai`; also the SMC op enum for firmware-mediated resource control.

Dependencies/integration: consumed by nearly every MediaTek common source here. It describes how SoC-specific drivers provide register layouts, callback hooks, resource managers, memif arrays, and sub-DAI inventories.

Risks/study notes: this is effectively the ABI between common helpers and SoC-specific implementations. Fields with negative register indices are used as “not supported” sentinels, so callers must honor that convention consistently.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-btcvsd.c`
Purpose: standalone ALSA component for MediaTek Bluetooth SCO CVSD/mSBC audio over shared BT SRAM/mailbox hardware.

Important symbols/configuration: `struct mtk_btcvsd_snd` and `struct mtk_btcvsd_snd_stream` hold TX/RX state; the IRQ handler moves packetized data between BT SRAM and software ring buffers; `mtk_btcvsd_snd_read()/write()` implement copy-based PCM transfer; controls expose band selection, loopback, mute, IRQ/timeout state, and timestamp data. The component registers PCM callbacks directly without DAIs.

Dependencies/integration: depends on syscon/regmap for infra interrupt masking, two MMIO regions from DT, a dedicated IRQ, and ASoC component callbacks. This is separate from the normal AFE memif path and behaves more like a protocol endpoint than a generic PCM DMA engine.

Risks/study notes: heavy statefulness and packet accounting mean underrun/overflow handling is complex; the driver uses waits on BT IRQ cadence and internal packet counters rather than normal DMA positions. It directly uses `copy_to_user`/`copy_from_iter` style flow in PCM copy ops. Several paths log warnings instead of failing hard, so misbehavior may surface as glitches rather than probe errors.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dai-adda-common.c`
Purpose: small helper file translating sample rates into MediaTek ADDA DL/UL hardware enum values.

Important symbols/configuration: exported `mtk_adda_dl_rate_transform()` and `mtk_adda_ul_rate_transform()`.

Dependencies/integration: depends on `struct mtk_base_afe` only for logging; used by SoC-specific ADDA DAIs elsewhere.

Risks/study notes: unsupported rates silently fall back to 48 kHz enum values after logging, so callers do not get hard validation here.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dai-adda-common.h`
Purpose: public enums and prototypes for ADDA rate conversion helpers.

Important symbols/configuration: `enum adda_input_mode_rate`, `enum adda_voice_mode_rate`, `enum adda_rxif_delay_data`, and the two helper declarations.

Dependencies/integration: consumed by SoC-specific MediaTek analog front-end code.

Risks/study notes: the enums encode hardware register values, not raw Hertz, so they are part of the common translation contract.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dsp-sof-common.c`
Purpose: MediaTek sound-card glue for coexistence with SOF topologies, especially BE fixup routing and late DAPM route creation.

Important symbols/configuration: exported `mtk_sof_dai_link_fixup()`, `mtk_sof_card_probe()`, `mtk_sof_card_late_probe()`, and `mtk_sof_dailink_parse_of()`. Internal helpers `mtk_sof_find_tplg_be()` and `mtk_sof_check_tplg_be_dai_link_fixup()` locate the active SOF backend associated with a normal backend so that topology-driven `be_hw_params_fixup` can be reused.

Dependencies/integration: uses `struct mtk_soc_card_data` and `struct mtk_sof_priv` from headers here, DPCM FE/BE walking, DAPM route insertion, and existing `be_hw_params_fixup` callbacks from normal links or SOF component drivers. It is wired by `mtk_soundcard_common_probe()` when an ADSP phandle is present.

Risks/study notes: it overwrites `be_hw_params_fixup` on all no-PCM links and preserves originals in a side list, so ordering and lifetime matter. DAPM route patching is dynamic and based on CPU DAI widgets discovered at runtime. OF parsing can replace the card’s link table with a filtered subset, which changes later link iteration behavior.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dsp-sof-common.h`
Purpose: declarations for MediaTek SOF interop structures and helpers.

Important symbols/configuration: `struct sof_conn_stream`, `struct mtk_dai_link`, `struct mtk_sof_priv`, plus prototypes for SOF fixup/probe/OF parsing helpers.

Dependencies/integration: included by MediaTek machine/sound-card code that wants SOF-aware routing.

Risks/study notes: `struct sof_conn_stream` is the key mapping object between a normal link, a SOF BE link, a DAPM widget name, and stream direction.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-soc-card.h`
Purpose: shared per-card private-data definition for MediaTek machine drivers.

Important symbols/configuration: `struct mtk_soc_card_data` holds `sof_priv`, the saved SOF fixup list, platform card data, optional accdet component, and opaque machine-private data.

Dependencies/integration: used by `mtk-dsp-sof-common.c` and `mtk-soundcard-driver.c`.

Risks/study notes: this is a small but central handshake structure between generic card-probe logic and SoC/machine-specific extensions.

## `sources/bpf-next/sound/soc/mediatek/common/mtk-soundcard-driver.c`
Purpose: generic MediaTek sound-card probe/parsing helper, handling DT link parsing, optional codec dummies, clock-provider format parsing, optional SOF/ADSP integration, accessory-detect lookup, and common startup constraints.

Important symbols/configuration: `parse_dai_link_info()` plus helpers `set_card_codec_info()` and `set_dailink_daifmt()` populate card links from DT subnodes. `mtk_soundcard_startup()` applies per-direction rate/channel constraints from platform card data; `mtk_soundcard_common_probe()` is the main orchestrator that sets card name, routing, platform nodes, optional ADSP/SOF behavior, optional legacy probe path, and finally registers the card.

Dependencies/integration: depends on `mtk-dsp-sof-common.h`, `mtk-soc-card.h`, and an external `mtk_soundcard_pdata`/`mtk_platform_card_data` contract from headers not shown here. It is the high-level common machine-driver layer above the AFE/DAI helpers.

Risks/study notes: it conditionally mutates `card->dai_link` and `card->name`, then restores links on failure; that makes probe order and cleanup important. If no `audio-routing` exists it falls back to a legacy machine-specific callback, so the file supports two configuration models. The generic parser sets dummy codecs when no codec child is present, enabling dynamic or DSP-routed links.
