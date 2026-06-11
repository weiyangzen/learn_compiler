## `sources/bpf-next/sound/ppc/tumbler.c`
Purpose: low-level ALSA mixer/control driver for PowerMac Tumbler/TAS3001c and Snapper/TAS3004 audio codecs, combining I2C codec programming with PowerMac GPIO mute/detect/reset handling.

- Important symbols: `struct pmac_tumbler` stores codec state, GPIO descriptors, saved suspend state, DRC/capture config; `tumbler_init_client()` and `snapper_init_client()` program codec startup registers; `tumbler_set_master_volume()`, `tumbler_set_drc()`, `snapper_set_drc()`, `tumbler_set_mono_volume()`, and `snapper_set_mix_vol()` translate ALSA controls into codec register writes.
- ALSA integration: `snd_kcontrol_new` arrays `tumbler_mixers[]` and `snapper_mixers[]` define mixer surface; `snd_pmac_tumbler_init()` allocates state, discovers OF/I2C/GPIO resources, registers controls, wires suspend/resume and optional automute callbacks/IRQs.
- Platform dependencies: PowerMac-specific helpers (`pmac_call_feature`, `snd_pmac_keywest_*`, OF node scanning, `irq_of_parse_and_map`), TAS register layout constants, and `tumbler_volume.h` lookup tables.
- Risks: global `device_change`/`device_change_chip` imply singleton behavior rather than per-device work state; many setter paths ignore I2C write failures after state mutation; GPIO polarity derivation contains device-tree fallback “crude hacks”; suspend/resume correctness depends on replaying shadow state in the right order.
- Study notes: follow the control path from ALSA `put` callbacks to I2C block writes; automute logic is centered in `device_change_handler()` and mutates mute GPIOs, DRC, and master volume after headphone/lineout detect changes.

## `sources/bpf-next/sound/ppc/tumbler_volume.h`
Purpose: lookup tables mapping user-visible mixer indices to TAS codec register encodings.

- Important symbols: `master_volume_table[]`, `mixer_volume_table[]`, `treble_volume_table[]`, `bass_volume_table[]`, plus Snapper-specific bass/treble tables.
- Integration role: `tumbler.c` clamps ALSA integer values against `ARRAY_SIZE(...)` and uses these tables to pack 1-byte or 3-byte codec register payloads.
- ABI/tooling relevance: the tables define the effective gain curve and user control granularity; comments document intended dB ranges and 0.5 dB steps.
- Risks: no named enum-to-dB abstraction exists here, so table ordering is the API contract; mismatched table size assumptions in callers would silently change control ranges.
- Study notes: compare `master_volume_table` vs `mixer_volume_table`; both represent gain ramps but target different codec registers and packing widths.

## `sources/bpf-next/sound/sh/Kconfig`
Purpose: Kconfig entry point for SuperH ALSA drivers outside ASoC.

- Important config: `SND_SUPERH` gates the submenu; `SND_AICA` depends on `SH_DREAMCAST && SH_DMA_API`; `SND_SH_DAC_AUDIO` depends on `CPU_SH3 && HIGH_RES_TIMERS`.
- Dependency role: both leaf configs `select SND_PCM`; `SND_AICA` also selects `G2_DMA`, reflecting its platform DMA coupling.
- Integration role: splits legacy SH audio support from generic ASoC support, as noted in help text.
- Risks: feature availability is tightly architecture-bound; build enablement is impossible without matching SuperH platform symbols.
- Study notes: this file is purely build-time policy; runtime behavior lives in `aica.c` and `sh_dac_audio.c`.

## `sources/bpf-next/sound/sh/Makefile`
Purpose: build mapping for SH ALSA objects.

- Important symbols: composite objects `snd-aica-y := aica.o` and `snd-sh_dac_audio-y := sh_dac_audio.o`.
- Integration role: `obj-$(CONFIG_SND_AICA)` and `obj-$(CONFIG_SND_SH_DAC_AUDIO)` produce the final modules when Kconfig enables them.
- Dependencies: directly mirrors `sound/sh/Kconfig` symbols; no conditional subobject complexity.
- Risks: minimal; the only ABI impact is module naming (`snd-aica`, `snd-sh_dac_audio`).
- Study notes: use this with Kconfig to see exact module outputs for the SH subset.

## `sources/bpf-next/sound/sh/aica.c`
Purpose: Dreamcast Yamaha AICA ALSA PCM driver, including firmware loading, SPU memory programming, DMA scheduling, timer-driven period handling, and simple mixer controls.

- Important symbols: SPU helpers (`spu_write_wait`, `spu_memset`, `spu_memload`, `spu_reset`), PCM ops (`snd_aicapcm_pcm_*`), DMA work/timer path (`run_spu_dma`, `aica_period_elapsed`), firmware loader `load_aica_firmware()`, and platform glue `snd_aica_probe()/aica_init()`.
- Dependencies: Dreamcast SH platform DMA (`dma_xfer`, `dma_wait_for_completion`), fixed MMIO addresses from `aica.h`, firmware file `aica_firmware.bin`, platform device registration, and ALSA PCM/control APIs.
- Integration role: registers a synthetic platform device with memory resources, loads ARM7 firmware into SPU RAM at module init, then exposes one playback PCM and two simple controls (`PCM Playback Switch`, `PCM Playback Volume`).
- Risks: timer/workqueue synchronization is subtle; `snd_aicapcm_pcm_trigger(STOP)` only halts the channel and relies on `.sync_stop` for timer/work cleanup; several mixer controls are marked TODO and not stateful; direct `local_irq_save` around MMIO/DMA sequencing suggests tight hardware timing assumptions.
- Study notes: understand startup as firmware load first, then PCM open allocates `struct aica_channel`, first DMA fill primes all periods, subsequent timer ticks schedule period DMA and `snd_pcm_period_elapsed()`.

## `sources/bpf-next/sound/sh/aica.h`
Purpose: shared hardware definitions and driver-private structs for the AICA driver.

- Important symbols: fixed physical addresses (`G2_FIFO`, `SPU_MEMORY_BASE`, `ARM_RESET_REGISTER`), buffer sizing constants, DMA/channel constants, command enums (`AICA_CMD_*`), format enums (`SM_*`), `struct aica_channel`, and `struct snd_card_aica`.
- Integration role: `aica.c` uses this header as the register/ABI contract for SPU memory layout and control block format written into device RAM.
- ABI relevance: `struct aica_channel` layout is effectively hardware-facing because `spu_memload()` copies it into SPU control memory.
- Risks: all addresses and sizes are hard-coded and platform-specific; any struct layout drift would break firmware/hardware communication.
- Study notes: read this before `aica.c`; it explains why the PCM driver is non-generic and why only one fixed buffer/period scheme is offered.

## `sources/bpf-next/sound/sh/sh_dac_audio.c`
Purpose: ALSA playback driver for the simple SuperH on-chip DAC using an hrtimer-fed software ring buffer.

- Important symbols: `struct snd_sh_dac` state, timer helpers (`dac_audio_start_timer`, `dac_audio_reset`), PCM ops (`snd_sh_dac_pcm_*`), hrtimer callback `sh_dac_audio_timer()`, and constructor/probe helpers.
- Dependencies: platform `struct dac_audio_pdata` callbacks (`start`, `stop`, `buffer_size`, `channel`), `sh_dac_output()` from `<cpu/dac.h>`, and a fixed 8 kHz unsigned 8-bit mono ALSA hardware profile.
- Integration role: allocates a software buffer, exposes one playback PCM, copies/silences user data into that buffer, and clocks samples out one byte at a time from the hrtimer callback.
- Risks: the timer callback dereferences `chip->substream` and runtime state directly, so ordering around close/stop matters; `wakeups_per_second = 1e9 / rate` assumes one timer wakeup per sample and therefore high interrupt load; ring-buffer handling is simple and may be fragile around wrap and partially written regions.
- Study notes: unlike DMA-driven drivers, this one is software-push: userspace fills `data_buffer`, timer drains it and calls `snd_pcm_period_elapsed()` based on processed byte count.

## `sources/bpf-next/sound/soc/Kconfig`
Purpose: top-level ASoC configuration menu and feature fan-out.

- Important config: `SND_SOC` selects core ALSA pieces (`SND_PCM`, `SND_JACK`, optional regmaps, optional `AC97_BUS`); feature toggles include `SND_SOC_GENERIC_DMAENGINE_PCM`, `SND_SOC_COMPRESS`, `SND_SOC_TOPOLOGY`, `SND_SOC_ACPI`, and `SND_SOC_USB`.
- Test/config role: KUnit knobs for topology/card/utils/ops allow building isolated test modules.
- Integration role: sources all per-vendor/per-subsystem Kconfig trees, so this is the root dispatcher for all SoC audio support in the subset.
- Risks: many downstream drivers assume optional symbols like topology or ACPI are selected by these gates; build behavior changes substantially with these booleans.
- Study notes: read this with `sound/soc/Makefile`; Kconfig defines feature presence, Makefile defines object composition.

## `sources/bpf-next/sound/soc/Makefile`
Purpose: build graph for the ASoC core and all vendor subtrees.

- Important symbols: `snd-soc-core-y` composes core objects, with optional additions for compress, topology, DMAengine PCM, and AC97; test objects are emitted directly under their KUnit configs.
- Integration role: exports `snd-soc-core.o`, optional `snd-soc-acpi.o`, `soc-usb.o`, and recurses into all vendor directories including `adi/`, `amd/`, and `sdw_utils/`.
- Dependencies: mirrors `sound/soc/Kconfig` symbols exactly; this is the module/object realization of those menu choices.
- Risks: topology and DMAengine support are injected conditionally into the core object, so symbol availability can vary across builds.
- Study notes: useful for understanding whether a feature is built into `snd-soc-core.o` versus a standalone module.

## `sources/bpf-next/sound/soc/adi/Kconfig`
Purpose: Kconfig for Analog Devices softcore ASoC CPU DAIs.

- Important config: `SND_SOC_ADI_AXI_I2S` and `SND_SOC_ADI_AXI_SPDIF`, both selecting `SND_SOC_GENERIC_DMAENGINE_PCM` and `REGMAP_MMIO`.
- Integration role: exposes two simple platform drivers for ADI FPGA/soft IP blocks.
- Dependencies: build assumes MMIO register access via regmap and DMAengine PCM backend support.
- Risks: there are no platform-specific dependency guards besides the selected support pieces; correctness depends on matching device tree compatibles.
- Study notes: these options directly map to `axi-i2s.c` and `axi-spdif.c`.

## `sources/bpf-next/sound/soc/adi/Makefile`
Purpose: build mapping for ADI ASoC drivers.

- Important symbols: `snd-soc-adi-axi-i2s-y := axi-i2s.o` and `snd-soc-adi-axi-spdif-y := axi-spdif.o`.
- Integration role: each Kconfig symbol builds one standalone module/object.
- Dependencies: mirrors `sound/soc/adi/Kconfig`.
- Risks: none beyond standard module naming and symbol linkage.
- Study notes: minimal, but confirms there is no shared helper object in this subtree.

## `sources/bpf-next/sound/soc/adi/axi-i2s.c`
Purpose: ASoC CPU DAI driver for the ADI AXI-I2S softcore, using MMIO regmap plus DMAengine PCM.

- Important symbols: register constants for reset/control/clock/FIFOs, `struct axi_i2s`, DAI ops (`axi_i2s_trigger`, `axi_i2s_hw_params`, `axi_i2s_startup`, `axi_i2s_shutdown`), OF parser `axi_i2s_parse_of()`, and probe/remove hooks.
- Dependencies: device tree `dma-names` determines capture/playback capability; requires `"axi"` and `"ref"` clocks, regmap MMIO, and DMAengine PCM registration.
- Integration role: probe builds one `snd_soc_dai_driver`, fills playback/capture capabilities and DMA addresses from discovered resources, constrains sample rates with a `snd_ratnum` derived from `clk_ref`, then registers component + DMAengine PCM.
- Risks: `axi_i2s_dai` is a static global mutated at probe time, so multiple instances with different capabilities could interfere; clock divider math assumes a fixed 64-bit frame; only 32-bit sample formats are exposed.
- Study notes: startup resets the relevant FIFO and constrains rates, `hw_params` programs word size/divider, and trigger only toggles TX/RX enable bits.

## `sources/bpf-next/sound/soc/adi/axi-spdif.c`
Purpose: ASoC playback-only driver for the ADI AXI SPDIF transmitter softcore.

- Important symbols: register/bitfield constants, `struct axi_spdif`, DAI ops for trigger/startup/shutdown/hw_params, and probe/remove logic.
- Dependencies: `"axi"` and `"ref"` clocks, regmap MMIO, DMAengine PCM, and DT compatible `"adi,axi-spdif-tx-1.00.a"`.
- Integration role: exposes a playback DAI with 2-channel `S16_LE`; probe computes DMA FIFO address and a rational-rate constraint from `clk_ref/128`, registers the component, and attaches generic DMAengine PCM.
- Risks: only sample rates matching the rational clock constraint are usable; sample-frequency status bits are only specialized for 32/44.1/48 kHz, all others map to “N/A”; the static global DAI pattern has the same multi-instance caveat as `axi-i2s.c`.
- Study notes: unlike the I2S driver, SPDIF startup also sets `TXEN`, while trigger toggles `TXDATA` separately.

## `sources/bpf-next/sound/soc/amd/Kconfig`
Purpose: top-level AMD ASoC menu spanning older ACP machine drivers, ACP generations, config-selection helpers, and the newer common ACP subtree.

- Important config: legacy/machine-driver entries such as `SND_SOC_AMD_CZ_*`, hardware generation toggles (`SND_SOC_AMD_ACP3x`, `ACP5x`, `ACP6x`, `RENOIR`, `PS`), config-selection helper `SND_AMD_ACP_CONFIG`, and inclusion of `sound/soc/amd/acp/Kconfig`.
- Integration role: bridges two eras of AMD audio support in this subset: older monolithic machine/PCM drivers in `sound/soc/amd/` and newer decomposed ACP common drivers under `sound/soc/amd/acp/`.
- Dependencies: heavily ACPI/I2C/PCI/X86/SoundWire gated, with many codec selects wired into machine configs.
- Risks: naming is dense and overlapping; several configs depend on helper symbols that themselves auto-select more infrastructure, so enablement chains are easy to misread.
- Study notes: keep the older `acp-pcm-dma.c` path separate from the newer `acp/*.c` path when tracing runtime behavior.

## `sources/bpf-next/sound/soc/amd/Makefile`
Purpose: build mapping for the older AMD ACP/ASoC subtree plus handoff into generation-specific directories.

- Important symbols: standalone objects like `acp_audio_dma.o`, `snd-acp-config.o`, and machine drivers (`snd-soc-acp-*.o`); directory recursion for `raven/`, `renoir/`, `vangogh/`, `yc/`, `acp/`, `ps/`.
- Integration role: ties `sound/soc/amd/Kconfig` symbols to the older driver files in this manifest and to the newer ACP common subtree.
- Risks: two ACP frameworks coexist in one directory tree; module naming alone does not make architectural boundaries obvious.
- Study notes: if a config selects `SND_AMD_ACP_CONFIG`, both `acp/` and `snd-acp-config.o` are built.

## `sources/bpf-next/sound/soc/amd/acp-config.c`
Purpose: ACP machine/config selection helper exporting platform flags and ACPI machine tables for AMD SOF/legacy routing decisions.

- Important symbols: `config_table[]` DMI-based overrides for older ACP revisions, `snd_amd_acp_find_config()`/`snd_amd_acp_acpi_find_config()`, mutable global `acp_quirk_data`, and exported `snd_soc_acpi_amd_*_sof_machines[]` tables.
- Dependencies: PCI revision/device ID, ACPI property `"acp-audio-config-flag"`, DMI matching, `mach-config.h`, and SOF AMD ACP definitions from `../sof/amd/acp.h`.
- Integration role: on ACP 7.0+ it prefers BIOS/ACPI flags unless overridden by a DMI blacklist; on older revisions it falls back to DMI tables; machine arrays provide codec-ID-to-driver/topology/firmware mapping for later ACPI machine discovery.
- Risks: `acp_quirk_data` is global mutable state shared through `.pdata` pointers into machine tables; DMI table maintenance is critical because mismatches change whether SOF or legacy drivers bind.
- Study notes: this file does not register devices itself; it supplies policy and lookup tables consumed elsewhere.

## `sources/bpf-next/sound/soc/amd/acp-da7219-max98357a.c`
Purpose: AMD Carrizo/Stoney machine driver supporting two headset codec variants (DA7219 or RT5682), MAX98357A speaker amp, and ADAU7002 DMIC links.

- Important symbols: headset init paths `cz_da7219_init()` / `cz_rt5682_init()`, codec-clock helpers (`da7219_clk_enable`, `rt5682_clk_enable`), many per-link startup ops that force `48 kHz` stereo and program `struct acp_platform_info`, DAI link arrays `cz_dai_7219_98357[]` / `cz_dai_5682_98357[]`, and `cz_probe()`.
- Dependencies: ACPI IDs `"AMD7219"` and `"AMDI5682"`, ACP DMA platform `"acp_audio_dma.0"`, DesignWare I2S CPU DAIs, codec drivers/headers, regulator framework for the DA7219/ADAU7002 fixed 1.8V supply, and global `acp_bt_uart_enable`.
- Integration role: picks one static `snd_soc_card` via ACPI match data, optionally registers a fixed regulator, allocates `acp_platform_info`, registers DAI links/routes/widgets, and uses startup callbacks to tell the ACP DMA engine which I2S instance/channel each stream should use.
- Risks: several clocks are held in static globals rather than per-card state; playback/capture rate is hard-constrained to 48 kHz stereo; one code path enables only `bclk` and another only `wclk`, so clock ownership is asymmetric and worth auditing.
- Study notes: the “machine” part here is mostly topology + constraints + ACP routing metadata; actual DMA execution happens in `acp-pcm-dma.c`.

## `sources/bpf-next/sound/soc/amd/acp-es8336.c`
Purpose: machine driver for AMD Stoney/Jadeite-class systems using the ES8336/ES8316 codec with speaker power GPIO control.

- Important symbols: `st_es8336_init()` for jack setup, `st_es8336_codec_startup()` forcing 48 kHz stereo and populating `acp_platform_info`, DAPM speaker-power supply event `sof_es8316_speaker_power_event()`, late ACPI GPIO hookup `st_es8336_late_probe()`, DMI quirk table, and `st_es8336_probe()`.
- Dependencies: ACPI match `"AMDI8336"`, codec device `"ESSX8336"`, GPIO consumer/ACPI GPIO mapping, ACP DMA platform `"acp_audio_dma.0"`, and DMI product detection.
- Integration role: selects the card only on recognized DMI systems, registers routes/widgets/controls, acquires the codec-side `"pa-enable"` GPIO during late probe, and uses startup metadata to map both playback and capture onto `I2S_MICSP_INSTANCE`.
- Risks: card selection is entirely DMI-driven and returns `-ENODEV` otherwise; `codec_dev` and `gpio_pa` are static globals; codec naming mixes ES8336 machine naming with `"ES8316 HiFi"` DAI naming, so variant mapping deserves attention.
- Study notes: this is another thin machine layer; actual audio movement is delegated to ACP platform/DMA code.

## `sources/bpf-next/sound/soc/amd/acp-pcm-dma.c`
Purpose: older AMD ACP 2.x PCM DMA platform driver, directly programming ACP SRAM, page tables, descriptors, DMA channels, I2S routing, interrupts, and PM.

- Important symbols: hardware profiles `acp_pcm_hardware_*`, low-level helpers (`acp_reg_read/write`, `config_acp_dma_channel`, `config_dma_descriptor_in_sram`, `acp_pte_config`, `acp_dma_start/stop`, `acp_init/deinit`), IRQ handler `dma_irq_handler()`, PCM callbacks (`acp_dma_open/hw_params/prepare/trigger/pointer/delay/close`), and driver probe/remove/PM ops.
- Dependencies: ACP register masks from `acp.h`, platform data carrying `asic_type`, ALSA SoC component callbacks, runtime PM, and direct MMIO access to ACP DMA/I2S blocks.
- Integration role: registers as ASoC platform `"acp_audio_dma"`, receives per-stream routing metadata from machine drivers via `struct acp_platform_info`, builds ACP page tables/descriptors against ALSA DMA buffers, and advances periods from ACP DMA interrupts.
- Risks: this file is hardware-critical and stateful; descriptor indices, SRAM banks, and byte-counter math are manually coordinated; a duplicate `#define DRV_NAME` exists; capture period handling reprograms descriptor channels in IRQ context; bank power management differs by ASIC type and is easy to regress.
- Study notes: split the model into three layers: ALSA PCM callbacks decide routing, DMA descriptor setup maps system RAM to ACP SRAM to I2S, and IRQ/pointer logic reports progress back to ALSA.

## `sources/bpf-next/sound/soc/amd/acp-rt5645.c`
Purpose: simple AMD Carrizo machine driver for Realtek RT5645 playback/capture over ACP DMA.

- Important symbols: `cz_aif1_hw_params()` sets codec PLL/sysclk from `CZ_PLAT_CLK` and stream rate, `cz_init()` installs jack detection, `cz_dai_rt5650[]` defines separate playback/capture links, and `cz_probe()` registers the card.
- Dependencies: ACPI match `"AMDI1002"`, RT5645 codec support, DesignWare I2S CPU DAIs, and platform `"acp_audio_dma.0"`.
- Integration role: exposes widgets/routes for headphones/speakers/mics and leaves DMA/routing execution to the ACP DMA platform.
- Risks: no explicit channel/rate constraints are imposed here, so behavior relies on lower layers and codec support; card state is static-global style.
- Study notes: this is the smallest AMD machine driver in the subset and is a good baseline before reading the more complex DA7219/RT5682 machine file.

## `sources/bpf-next/sound/soc/amd/acp.h`
Purpose: shared constants, register-derived offsets, descriptor indices, and private structs for the older AMD ACP DMA driver path.

- Important symbols: PTE offsets, SRAM bank addresses, DMA channel numbers, descriptor index assignments, I2S instance IDs, destination encodings, `struct audio_substream_data`, `struct audio_drv_data`, `struct acp_platform_info`, and `acp_dma_dscr_transfer_t`.
- Integration role: `acp-pcm-dma.c` and machine drivers use this as the contract for passing stream-routing metadata and programming ACP DMA.
- ABI relevance: descriptor layout and buffer/window offsets are hardware-facing; `struct acp_platform_info` is the machine-to-platform handoff object.
- Risks: hard-coded descriptor numbering and bank allocation encode strong assumptions about concurrent stream layout; some constants are ASIC-specific and guarded only in caller logic.
- Study notes: treat this as the map needed to decode `acp-pcm-dma.c`; without it the routing logic is opaque.

## `sources/bpf-next/sound/soc/amd/acp/Kconfig`
Purpose: Kconfig for the newer modular AMD ACP common stack.

- Important config: common layers (`SND_SOC_AMD_ACP_COMMON`, `..._PDM`, `..._I2S`, `..._PCM`, `..._PCI`, `..._MACH`), generation-specific drivers (`SND_AMD_ASOC_RENOIR`, `REMBRANDT`, `ACP63`, `ACP70`), and machine/SoundWire helper symbols.
- Integration role: defines the decomposed ACP architecture used by `sound/soc/amd/acp/*`, where PCI/common/PCM/I2S/PDM/machine roles are separate modules.
- Dependencies: largely `X86 && PCI && ACPI`, with SoundWire/I2C gating for machine layers.
- Risks: many symbols are invisible helper toggles; understanding selection chains requires reading both this file and `acp/Makefile`.
- Study notes: this subtree is distinct from the older `acp-pcm-dma.c` design even though the names overlap.

## `sources/bpf-next/sound/soc/amd/acp/Makefile`
Purpose: build graph for the newer modular AMD ACP common stack.

- Important symbols: common objects (`snd-acp-pcm`, `snd-acp-i2s`, `snd-acp-pdm`, `snd-acp-legacy-common`, `snd-acp-pci`, `snd-amd-acpi-mach`), generation drivers (`snd-acp-renoir`, `snd-acp-rembrandt`, `snd-acp63`, `snd-acp70`), and machine/SoundWire objects.
- Integration role: turns the ACP common Kconfig symbols into discrete modules and defines which source files compose each.
- Dependencies: mirrors `sound/soc/amd/acp/Kconfig`; `snd-acp-legacy-mach` includes `acp3x-es83xx/acp3x-es83xx.o` as part of the module.
- Risks: module boundaries are nontrivial; symbol providers like `snd-soc-acpi-amd-match.o` and namespace exports matter for linkage.
- Study notes: useful for seeing that `acp-i2s.c` is not a standalone driver but a library-style piece linked into larger ACP modules.

## `sources/bpf-next/sound/soc/amd/acp/acp-i2s.c`
Purpose: generic ACP I2S/TDM DAI operations for the newer modular AMD ACP stack.

- Important symbols: clock-programming helper `acp_set_i2s_clk()`, DAI ops `acp_i2s_set_fmt`, `acp_i2s_set_tdm_slot`, `acp_i2s_hwparams`, `acp_i2s_prepare`, `acp_i2s_trigger`, `acp_i2s_startup`, and exported `asoc_acp_cpu_dai_ops`.
- Dependencies: `amd.h` types/macros, `struct acp_chip_info` and `struct acp_stream`, per-revision register layouts, and upstream component/CPU-DAI registration done elsewhere.
- Integration role: stores stream routing metadata in `struct acp_stream`, programs sample resolution/TDM format/clock divisors/FIFO windows, and enables threshold interrupts for SP/BT/HS I2S instances.
- Risks: behavior changes by ACP revision are spread across switch statements; TDM slot encoding differs between revisions; several calculations only support specific formats/channels; trigger assumes ring-buffer/fifo state already prepared by other ACP layers.
- Study notes: this file is best read alongside `acp-legacy-common.c`, which provides complementary restore/IRQ/common-hw logic for the same modular stack.

## `sources/bpf-next/sound/soc/amd/acp/acp-legacy-common.c`
Purpose: common hardware/interrupt/power/config logic for modular AMD ACP legacy-style platforms.

- Important symbols: exported resource descriptors (`rn_rsrc`, `rmb_rsrc`, `acp63_rsrc`, `acp70_rsrc`), IRQ path `acp_irq_handler()`, interrupt helpers `acp_enable_interrupts()/acp_disable_interrupts()`, restore helpers for PDM/I2S state, power/reset routines `acp_init()/acp_deinit()`, machine selection `acp_machine_select()`, and config detection `check_acp_config()`.
- Dependencies: `amd.h`, ACPI/PCI/DMI, `mach-config.h`, and structures like `acp_chip_info`, `acp_stream`, `snd_acp_hw_ops` defined outside this manifest.
- Integration role: provides reusable exported logic used by generation-specific ACP drivers: initialize/reset hardware, pick machine devices, restore stream programming after resume, and determine whether PDM/I2S blocks are present from pin config/ACPI state.
- Risks: several exported globals (`acp31_common_hw_ops`, etc.) are mutable copies of the same template; config detection mixes register inspection with ACPI child-property probing and `_WOV` evaluation; suspend/resume restore depends on earlier stream state remaining valid.
- Study notes: conceptually this is the policy/runtime hub for the newer ACP path; per-generation files likely bind these helpers into PCI drivers.

## `sources/bpf-next/sound/soc/amd/acp/acp-legacy-mach.c`
Purpose: generic legacy ACP machine-driver wrapper that instantiates card topology from `acp_card_drvdata` templates and ACPI/DMI data.

- Important symbols: several static `acp_card_drvdata` presets (`rt5682_rt1019_data`, `rt5682s_max_data`, `es83xx_rn_data`, etc.), optional codec-specific ops init in `acp_asoc_init_ops()`, suspend/resume wrappers, main probe `acp_asoc_probe()`, and `board_ids[]` mapping platform names to those templates.
- Dependencies: `acp-mach.h`, `acp3x-es83xx` helpers, ASoC ACPI machine data, DMI quirk table `acp_quirk_table`, and helper functions `acp_ops_*` / `acp_legacy_dai_links_create()` not shown here.
- Integration role: allocates a `snd_soc_card`, attaches the selected template, applies codec-specific ops, configures widgets/routes through helper callbacks, derives ACP revision from platform data, applies TDM DMI quirks, builds DAI links, then registers the card.
- Risks: much of the real behavior is delegated to helpers not visible here, so this file mainly wires policy; `driver_data` stores pointers cast through `kernel_ulong_t`, so lifetime relies on static storage; TDM quirk handling is boolean-ish and easy to miss.
- Study notes: this is the machine-layer counterpart to `acp-legacy-common.c`; one selects the card template, the other provides hardware/common ACP behavior.
