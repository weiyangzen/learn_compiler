## `sources/bpf-next/include/sound/cs42l42.h`
- Purpose: register map and bitfield definitions for the Cirrus Logic `CS42L42`/`CS42L83` ALSA SoC codec driver. This is the hardware contract for page-addressed register access, power sequencing, clocking, headset detection, ASP/S/PDIF, SRC, EQ, PLL, and timing constants.
- Important symbols/configuration: page constants such as `CS42L42_PAGE_10`; absolute register macros like `CS42L42_PWR_CTL1`, `CS42L42_PLL_CTL1`; bitfield shift/mask pairs throughout; precomposed headset switch patterns like `CS42L42_HSDET_SW_COMP1`; timing constants like `CS42L42_BOOT_TIME_US`, `CS42L42_PLL_LOCK_TIMEOUT_US`; chip IDs `CS42L42_CHIP_ID` and `CS42L83_CHIP_ID`.
- Dependencies: relies on generic kernel bit helpers such as `GENMASK()` and `BIT()`, but this header does not include them directly. It assumes inclusion from driver code with the right kernel headers already present.
- Integration role: primary low-level ABI between codec driver code and silicon. Any regmap, IRQ handling, jack detection, or clocking logic will build on these numeric definitions.
- Risks: this file is dense and highly stateful; comments warn about unsafe sequencing for `PLL_START` and `DETECT_MODE` when ADC/HP are powered down. There are a few suspicious names/definitions visible in the header itself, e.g. `CS42L42_TS_RS_GATE_MAS` spelling, `CS42L42_OSC_PDNB_STAT_MASK` shifting off `OSC_SW_SEL_STAT_SHIFT`, repeated switch presets, and mixed-case `CS42l42_SPDIF_CH_SEL`.
- Study notes: read by hardware block, not top-to-bottom. The most useful anchors are power/headset detect (`page 0x11`), clock/ASP (`0x12`), interrupts (`0x13`), PLL (`0x15`), and ASP RX/TX slot layout (`0x29`/`0x2A`).

## `sources/bpf-next/include/sound/cs42l43.h`
- Purpose: minimal external codec clock ID definitions for `CS42L43`.
- Important symbols/configuration: `CS42L43_SYSCLK`, `CS42L43_SYSCLK_MCLK`, `CS42L43_SYSCLK_SDW`.
- Dependencies: none beyond normal preprocessor use.
- Integration role: exposes stable IDs for `set_sysclk()`-style calls from machine or codec glue code.
- Risks: tiny API surface means the numeric values effectively become ABI; any mismatch with driver expectations would be silent.
- Study notes: this is a pure public-facing enum-like header, not a register map.

## `sources/bpf-next/include/sound/cs48l32.h`
- Purpose: external definitions and core device struct for the Cirrus Logic `CS48L32` codec/processor driver.
- Important symbols/configuration: FLL source IDs for `snd_soc_component_set_pll()` such as `CS48L32_FLL_SRC_MCLK1`; sysclk IDs like `CS48L32_CLK_SYSCLK_1`; clock source selectors like `CS48L32_CLK_SRC_FLL1`; internal driver struct `struct cs48l32` carrying `regmap`, `device`, reset GPIO, master clock, regulators, and IRQ.
- Dependencies: uses `struct regmap`, `struct device`, `struct gpio_desc`, `struct clk`, `struct regulator_bulk_data`, and `struct regulator` without including those type definitions here.
- Integration role: bridges ASoC clock-control APIs to device-specific numeric IDs and holds the per-device runtime resources.
- Risks: this is not a self-contained public header; includers must already have the relevant kernel subsystem types visible. The struct layout is driver-internal enough that changes would ripple through probe/power-management code.
- Study notes: pair this with the register header; this file defines the API-level IDs, while `cs48l32_registers.h` defines the silicon map.

## `sources/bpf-next/include/sound/cs48l32_registers.h`
- Purpose: large register-address and bitfield catalog for `CS48L32`, including DSP memory windows and IRQ/status/control registers.
- Important symbols/configuration: register addresses from device ID and clock blocks up through DSP X/Y/P memory windows; field masks/shifts like `CS48L32_SYSCLK_SRC_MASK`, `CS48L32_FLL_EN_MASK`, `CS48L32_MIXER_SRC_MASK`; DSP/firmware-related address ranges such as `CS48L32_DSP1_XMEM_PACKED_0` and `CS48L32_DSP1_PMEM_LAST`.
- Dependencies: preprocessor only; intended to be consumed by driver/regmap code.
- Integration role: this is the binary-tooling-relevant map for firmware loading, DSP memory access, mixer routing, EQ/DRC programming, FLL configuration, GPIO, and IRQ handling.
- Risks: address space is wide and heterogeneous, from small control registers to multi-megabyte DSP windows. Some comments reference intermediate control registers not defined as address macros in the visible snippet, so code likely computes or separately knows those offsets. Misusing packed vs unpacked DSP memory ranges would be easy.
- Study notes: split mental model into control plane (`0x0000`-ish, `0x1c00`, `0x180xx`) and DSP/data plane (`0x2000000+`). The repeated `*_INPUT1` blocks encode audio routing crossbars.

## `sources/bpf-next/include/sound/cs8403.h`
- Purpose: inline encode/decode helpers for Cirrus Logic `CS8403` and `CS8404` S/PDIF status-bit formats.
- Important symbols/configuration: conditional entry points `snd_cs8403_decode_spdif_bits`, `snd_cs8403_encode_spdif_bits`, `snd_cs8404_*`; compile-time renaming hooks through `SND_CS8403_DECL`, `SND_CS8403_DECODE`, etc.
- Dependencies: requires `struct snd_aes_iec958` and IEC958 status bit macros from ALSA headers, though they are not included here.
- Integration role: lets transmitter drivers translate between compact device-specific control bits and standard IEC958/AES channel-status bytes.
- Risks: the decode functions only OR status bits into `diga->status[]`; they do not clear previous contents. Callers must initialize the structure correctly. There is also an in-source `CHECKME` note about professional-mode bit ordering in `CS8403` encode logic.
- Study notes: consumer/professional branches are separate and asymmetric; verify caller zeroing before trusting decoded channel status.

## `sources/bpf-next/include/sound/cs8427.h`
- Purpose: register/bit definitions and exported function prototypes for the `CS8427` I2C-controlled AES3/S/PDIF transceiver.
- Important symbols/configuration: register addresses like `CS8427_REG_CONTROL1`; extensive per-register bit definitions for clock source, dataflow, serial input/output, interrupt status/masking, receiver errors, and CS/U buffer management; public APIs such as `snd_cs8427_create()`, `snd_cs8427_reg_write()`, `snd_cs8427_iec958_pcm()`.
- Dependencies: includes `<sound/i2c.h>` and forward-declares `struct snd_pcm_substream`.
- Integration role: machine/codec drivers use this as the protocol description for configuring transceiver routing and exposing IEC958 controls.
- Risks: many configuration fields are tightly coupled; e.g. dataflow, clocking, and buffer-transfer bits interact. The header shows at least one suspicious duplicate bit definition in `CS8427_REG_UDATABUF` (`DETUI` and `EFTUI` both use `1<<1`), so callers should confirm against datasheet/driver code.
- Study notes: start with `CONTROL1`, `CONTROL2`, `DATAFLOW`, and `CLOCKSOURCE`; those four registers explain most runtime behavior.

## `sources/bpf-next/include/sound/da7213.h`
- Purpose: platform-data contract for the Dialog `DA7213` codec driver.
- Important symbols/configuration: enums for micbias voltage, DMIC edge selection, sample phase, and DMIC clock rate; `struct da7213_platform_data` bundles those choices.
- Dependencies: none in this header.
- Integration role: board code can pass static analog and digital mic configuration into the codec driver.
- Risks: enum numeric values appear chosen to match hardware encodings; changing them would break configuration semantics.
- Study notes: this is pre-devicetree style configuration surface, not runtime control logic.

## `sources/bpf-next/include/sound/da7218.h`
- Purpose: platform-data definitions for `DA7218` and related variants.
- Important symbols/configuration: micbias enum with `DA7218_MICBIAS_1_2V = -1`; DMIC enums; headphone-detect tuning enums; `struct da7218_hpldet_pdata`; top-level `struct da7218_pdata`.
- Dependencies: uses `bool`.
- Integration role: exposes board-specific analog front-end choices and, for DA7218, headphone-detect thresholds/debounce behavior.
- Risks: the `-1` micbias enum entry is a sentinel-like value and stands out from the other register-style enums. `hpldet_pdata` is a pointer, so lifetime/ownership is external to the driver.
- Study notes: separate “common mic/DMIC settings” from “DA7217-only” and “DA7218-only” fields when tracing usage.

## `sources/bpf-next/include/sound/da7219-aad.h`
- Purpose: platform-data header for the `DA7219` accessory/headset detection (AAD) block.
- Important symbols/configuration: enums for micbias pulse level, button timing, mic-detect threshold, jack insert/remove debounce, detect polarity/rate, button averaging, ADC repeat count; `struct da7219_aad_pdata` containing IRQ, thresholds, and tunables.
- Dependencies: uses `u32` and `u8`.
- Integration role: provides board-tuned headset/button-detect parameters to the AAD subdriver.
- Risks: threshold fields (`a_d_btn_thr`, `d_b_btn_thr`, etc.) are raw byte values without local validation here. The driver must interpret them correctly.
- Study notes: this header is tuning-heavy; it matters most for headset UX and interrupt behavior, not audio streaming.

## `sources/bpf-next/include/sound/da7219.h`
- Purpose: platform-data definitions for the `DA7219` codec proper.
- Important symbols/configuration: micbias and mic input enums; `enum da7219_dai_clks` for WCLK/BCLK name slots; `struct da7219_pdata` with `wakeup_source`, DAI clock names, mic settings, and optional `aad_pdata`.
- Dependencies: forward-declares `struct da7219_aad_pdata`.
- Integration role: top-level board configuration entrypoint for codec probe, especially clock naming and accessory-detect hookup.
- Risks: `dai_clk_names` is indexed by enum order, so the constant ordering is part of the interface. `aad_pdata` ownership is external.
- Study notes: this is the parent companion to `da7219-aad.h`; the latter supplies the nested tuning block.

## `sources/bpf-next/include/sound/da9055.h`
- Purpose: simple platform-data header for the `DA9055` ALSA SoC codec driver.
- Important symbols/configuration: `enum da9055_micbias_voltage`; `struct da9055_platform_data` with micbias source selector and voltage.
- Dependencies: uses `bool`.
- Integration role: lets board code pick which MicBias pin is active and what bias level to apply.
- Risks: very small interface, so driver/board mismatches will be hard to diagnose if values are wrong.
- Study notes: purely static analog-front-end setup.

## `sources/bpf-next/include/sound/designware_i2s.h`
- Purpose: platform and DMA description header for Synopsys DesignWare I2S controllers.
- Important symbols/configuration: `struct i2s_clk_config_data`; `struct i2s_platform_data` with capabilities (`DWC_I2S_PLAY`, `DWC_I2S_RECORD`, `DW_I2S_SLAVE`, `DW_I2S_MASTER`), quirk flags, DMA hooks, and clock/power-init callbacks; `struct i2s_dma_data`; register offsets `I2S_RXDMA`/`I2S_TXDMA`; channel-count constants.
- Dependencies: includes DMAEngine and Linux types; forward-declares `struct dw_i2s_dev`.
- Integration role: machine/platform glue uses this to describe controller capabilities, quirk handling, and DMA connectivity to the common driver.
- Risks: many fields are `void *` and callback-based, so type discipline lives outside the compiler. Quirk flags change register interpretation and are easy to misuse.
- Study notes: the most important split is “static hardware capabilities” vs “DMA request/setup strategy”.

## `sources/bpf-next/include/sound/dmaengine_pcm.h`
- Purpose: generic ALSA DMAEngine PCM helper API and configuration types.
- Important symbols/configuration: inline `snd_pcm_substream_to_dma_direction()`; helper prototypes for hwparams translation, trigger, pointer, open/close, and channel request; `struct snd_dmaengine_dai_dma_data`; `struct snd_dmaengine_pcm_config`; driver flags such as `SND_DMAENGINE_PCM_DAI_FLAG_PACK`, `SND_DMAENGINE_PCM_FLAG_COMPAT`, `SND_DMAENGINE_PCM_FLAG_NO_DT`, `SND_DMAENGINE_PCM_FLAG_HALF_DUPLEX`; wrapper struct `dmaengine_pcm`.
- Dependencies: ALSA PCM/SoC and DMAEngine headers.
- Integration role: shared infrastructure for SoC DAIs that stream through DMAEngine instead of bespoke PCM backends.
- Risks: `SND_DMAENGINE_PCM_DAI_FLAG_PACK` deliberately shifts format validation burden onto the DAI driver. Compat-vs-devicetree channel discovery is configuration-sensitive. Half-duplex mode shares a channel between playback and capture and needs careful serialization.
- Study notes: understand `snd_dmaengine_dai_dma_data` first, then how `snd_dmaengine_pcm_config` chooses channel-discovery and slave-config preparation.

## `sources/bpf-next/include/sound/emu10k1.h`
- Purpose: the central hardware/driver header for Creative EMU10K1/Audigy-family devices, covering PCI registers, indexed voice registers, DSP/FX, MIDI, PCM, memory management, FPGA routing for E-MU cards, and the core driver state.
- Important symbols/configuration: `SUB_REG`/`SUB_REG_NC` macros that encode sub-register metadata into a combined register constant; large PCI register set (`PTR`, `DATA`, `IPR`, `HCFG`, etc.); per-voice register map (`CPF`, `PTRX`, `CVCF`, `CCCA`, `CCR`, etc.); EMU1010/Hana FPGA registers and routing source/destination IDs; major structs `snd_emu10k1`, `snd_emu10k1_pcm`, `snd_emu10k1_voice`, `snd_emu10k1_fx8010`, `snd_emu10k1_midi`, `snd_emu_chip_details`; many exported routines for creation, PCM, mixer, interrupts, register I/O, firmware, power management, memory allocation, and voice allocation.
- Dependencies: extensive ALSA core, rawmidi, hwdep, AC97, util_mem, timer, firmware, Linux locking/IO headers, plus UAPI `sound/emu10k1.h`.
- Integration role: this is effectively both datasheet summary and driver-internal ABI for the whole EMU10K1/Audigy stack, including SB Live, Audigy, E-MU 1010, and related hardware variants.
- Risks: high hardware complexity and lots of side effects. The comments explicitly mark some registers/functions as dangerous or meaningless on certain chips/voice modes. DMA mask differences, cache behavior, stereo-pair semantics, many spinlocks, and config-specific suspend state make this area error-prone.
- Study notes: start from `struct snd_emu10k1`, then learn the indexed register model (`PTR`/`DATA`), then the voice playback pipeline comments, then the FPGA routing tables for E-MU boards. The narrative comments are unusually valuable here.

## `sources/bpf-next/include/sound/emu10k1_synth.h`
- Purpose: small adapter header for exposing the EMU10K1 wavetable synth through the common EMUX sequencer layer.
- Important symbols/configuration: sequencer device ID `SNDRV_SEQ_DEV_ID_EMU10K1_SYNTH`; `struct snd_emu10k1_synth_arg`; `EMU10K1_MAX_MEMSIZE`.
- Dependencies: includes `sound/emu10k1.h` and `sound/emux_synth.h`.
- Integration role: passes chip pointer and synth resource limits into sequencer device registration.
- Risks: mostly an ABI shim; wrong `max_voices`/memory assumptions would affect synth behavior rather than streaming PCM.
- Study notes: read this after `emux_synth.h`, not before.

## `sources/bpf-next/include/sound/emu8000.h`
- Purpose: core definitions for the EMU8000 (AWE32/64) wavetable synthesizer.
- Important symbols/configuration: hardware limits like `EMU8000_MAX_DRAM`, `EMU8000_CHANNELS`, `EMU8000_DRAM_VOICES`; DMA mode flags; mixer/control enum; `struct snd_emu8000` containing ports, memory size, control state, mixer controls, and optional PCM device; exported functions for creation, raw register access, DMA channel control, FM init, EQ/reverb/chorus update, and effect loading.
- Dependencies: `emux_synth.h`, sequencer kernel headers, memory/control/PCM types through included headers.
- Integration role: hardware-specific backend for the common EMUX sequencer/soundfont layer.
- Risks: direct register and DRAM/DMA programming, plus user-provided effect blobs for chorus/reverb loading, make this a sensitive hardware interface.
- Study notes: separate the “sequencer-facing synth object” (`emu`) from the low-level port/DMA machinery.

## `sources/bpf-next/include/sound/emu8000_reg.h`
- Purpose: macro layer for composing EMU8000 register commands and performing typed register reads/writes.
- Important symbols/configuration: data-port address macros (`EMU8000_DATA0`..`DATA3`, `EMU8000_PTR`); `EMU8000_CMD(reg, chan)`; a large family of `*_READ` and `*_WRITE` macros mapping named logical registers to `snd_emu8000_peek*`/`poke*`; undocumented `EMU8000_HWCF7_WRITE`.
- Dependencies: expects `struct snd_emu8000` and the low-level accessors from `emu8000.h`.
- Integration role: gives the rest of the driver readable names for a heavily multiplexed register interface.
- Risks: these are macros, not inline functions, so argument side effects would be unsafe. The command format `(reg << 5) | chan` is central; any mismatch breaks all access.
- Study notes: useful as a Rosetta stone when reading EMU8000 voice setup code, since it converts opaque port writes into named operations.

## `sources/bpf-next/include/sound/emux_legacy.h`
- Purpose: OSS-compatibility constants for EMUX/EMU8000-style synth control and effect programming.
- Important symbols/configuration: `_EMUX_OSS_*` ioctl/control IDs; mode enum `EMUX_MD_*`; effect enum `EMUX_FX_*`; `EMUX_NUM_EFFECTS`; effect flag values `EMUX_FX_FLAG_OFF/SET/ADD`.
- Dependencies: includes `sound/seq_oss_legacy.h`.
- Integration role: compatibility layer between modern EMUX internals and older OSS synth control semantics.
- Risks: these numeric IDs are legacy ABI and effectively frozen. The effect index ordering must stay in sync with raw-effect tables elsewhere.
- Study notes: this is semantic metadata, not hardware access; most of its value is in mapping old userspace concepts to internal control slots.

## `sources/bpf-next/include/sound/emux_synth.h`
- Purpose: generic EMUX wavetable synthesizer framework shared by EMU8000/EMU10K1-style backends.
- Important symbols/configuration: `struct snd_emux_operators` callback table; resource constants like `SNDRV_EMUX_MAX_PORTS` and `SNDRV_EMUX_MAX_VOICES`; core structs `snd_emux`, `snd_emux_port`, `snd_emux_voice`, and optional `snd_emux_effect_table`; update flags such as `SNDRV_EMUX_UPDATE_VOLUME` and `SNDRV_EMUX_UPDATE_PITCH`; exported lifecycle helpers `snd_emux_new/register/free()`.
- Dependencies: ALSA sequencer, soundfont, OSS, virmidi, and the legacy compatibility header.
- Integration role: hardware-neutral sequencer/soundfont engine with hardware-specific operator hooks underneath.
- Risks: broad callback surface means backend correctness depends on many optional behaviors lining up. Voice state is concurrent and protected by both spinlocks and mutexes. The compile-time `SNDRV_EMUX_USE_RAW_EFFECT` flag alters structure contents and behavior.
- Study notes: the abstraction boundary is clear: `snd_emux_*` owns MIDI/sequencer policy and memory bookkeeping, while backend `ops` own actual voice/sample hardware programming.

## `sources/bpf-next/include/sound/es1688.h`
- Purpose: hardware and API header for ESS `ES488/ES1688` ISA audio chips.
- Important symbols/configuration: hardware IDs `ES1688_HW_*`; `struct snd_es1688`; port-offset macros and DSP command constants; mixer device register IDs and mixer-source bit definitions; exported functions for create, PCM, mixer, and reset.
- Dependencies: ALSA control/PCM and Linux IRQ headers.
- Integration role: shared driver contract for probe, PCM streaming, mixer programming, and low-level DSP control on ES1688-family devices.
- Risks: ISA-era port programming is very stateful. The header exposes shared playback/capture substream pointers and driver-managed locks, signaling that interrupt/data-path synchronization is central.
- Study notes: learn the port map first, then the mixer register IDs, then how the driver differentiates 688 vs 1688 hardware.

## `sources/bpf-next/include/sound/graph_card.h`
- Purpose: public parser hooks for ASoC audio graph card support.
- Important symbols/configuration: `GRAPH2_CUSTOM` callback type; `struct graph2_custom_hooks` with `hook_pre`, `hook_post`, and per-link-type custom handlers; parse/link functions `audio_graph_parse_of()`, `audio_graph2_parse_of()`, `audio_graph2_link_normal()`, `audio_graph2_link_dpcm()`, `audio_graph2_link_c2c()`.
- Dependencies: includes `sound/simple_card_utils.h`; uses OF `struct device_node` and helper types such as `struct simple_util_priv` and `struct link_info`.
- Integration role: lets board/machine drivers extend generic graph parsing for normal, DPCM, or codec-to-codec links.
- Risks: callback ordering and link-type dispatch matter; misuse can silently produce malformed DAI link topology.
- Study notes: treat this as orchestration glue around `simple_card` infrastructure rather than codec/controller logic.

## `sources/bpf-next/include/sound/gus.h`
- Purpose: major hardware/driver header for Gravis UltraSound GF1/InterWave-family devices, covering registers, DMA, memory allocation, voices, timers, MIDI UART, PCM, and sequencer integration.
- Important symbols/configuration: GUS/GF1 port macros; global and per-voice GF1 registers; memory owner/block flags; interrupt-handler masks; core structs `snd_gf1_mem_block`, `snd_gf1_dma_block`, `snd_gus_voice`, `snd_gf1`, and `snd_gus_card`; inline I/O helpers such as `snd_gf1_select_voice()` and UART accessors; broad exported API for memory, DMA, reset, mixer, PCM, creation, IRQs, UART, DRAM access, and timers.
- Dependencies: ALSA PCM/rawmidi/timer/sequencer/device APIs and Linux I/O primitives.
- Integration role: equivalent to `emu10k1.h` for the GUS family: it is the internal ABI and hardware description used across the whole driver.
- Risks: direct port I/O, multiple DMA paths, onboard DRAM management, many spinlocks/mutexes, and shared voice state make this concurrency-heavy. The memory allocator includes ownership/share metadata, so bugs can corrupt synth samples rather than just stream buffers.
- Study notes: begin with `struct snd_gus_card` and nested `snd_gf1`, then the port/register layout, then memory allocation and voice lifecycle. The inline helpers show expected access patterns.

## `sources/bpf-next/include/sound/hda-mlink.h`
- Purpose: conditional API for Intel HDA multi-link / extended multi-link support, especially SOF HDA and SoundWire integration.
- Important symbols/configuration: real function declarations under `CONFIG_SND_SOC_SOF_HDA_MLINK` for init/free, interrupt control, sync period programming, sync arm/go/wait, power up/down, SoundWire-specific helpers, link lookup, offload, suspend/resume, and microphone privacy state; fallback static inline stubs otherwise.
- Dependencies: forward-declares `struct hdac_bus` and `struct hdac_ext_link`; uses `struct mutex`, `u16`, `u32`, and `bool` via surrounding kernel headers.
- Integration role: abstracts optional multi-link hardware features behind one header so callers can compile regardless of config.
- Risks: config-disabled builds return harmless-looking defaults like `0`, `false`, or `NULL`. Callers must not confuse “feature absent” with “operation succeeded”. The `_unlocked` variants explicitly require external locking discipline.
- Study notes: separate generic EML operations from the SoundWire-specialized `*_sdw_*` subset; the stubs are part of the contract.

## `sources/bpf-next/include/sound/hda-sdw-bpt.h`
- Purpose: conditional interface for HDA SoundWire BPT operations.
- Important symbols/configuration: `hda_sdw_bpt_open()`, `hda_sdw_bpt_send_async()`, `hda_sdw_bpt_wait()`, `hda_sdw_bpt_close()`, `hda_sdw_bpt_get_buf_size_alignment()`; config-disabled versions emit `WARN_ONCE` and return `-EOPNOTSUPP`.
- Dependencies: includes `<linux/device.h>` and forward-declares `struct hdac_ext_stream` and `struct snd_dma_buffer`.
- Integration role: optional helper layer for opening paired TX/RX streams with DMA bandwidth and BDL sizing details.
- Risks: callers must handle the config-disabled path explicitly. The API exposes raw byte counts and DMA bandwidth, so sizing/alignment bugs are plausible.
- Study notes: this is a feature-gated transport helper, not generic PCM logic.

## `sources/bpf-next/include/sound/hda_chmap.h`
- Purpose: HDMI/HDA multichannel channel-allocation and channel-map helper API.
- Important symbols/configuration: `struct hdac_cea_channel_speaker_allocation`; `struct hdac_chmap_ops` with validation, TLV generation, PCM attachment, slot/channel mapping, and channel-count callbacks; `struct hdac_chmap`; helpers like `snd_hdac_channel_allocation()`, `snd_hdac_setup_channel_mapping()`, `snd_hdac_add_chmap_ctls()`.
- Dependencies: ALSA PCM and HDAudio headers.
- Integration role: centralizes CEA speaker allocation selection and runtime channel-map controls for HDA/HDMI-style devices.
- Risks: several hooks are overridable, so behavior may differ by codec/device. User-provided channel maps must be validated against both speaker allocation and hardware slot capabilities.
- Study notes: the key concepts are CA index, speaker mask, and ASP-slot channel assignment. The ops table shows where hardware-specific behavior plugs into generic HDMI channel-map logic.
