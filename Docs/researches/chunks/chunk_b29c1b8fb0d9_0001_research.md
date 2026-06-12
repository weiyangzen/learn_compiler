# Chunk Research: chunk_b29c1b8fb0d9_0001

Source path: `sources/linux/sound/soc/mediatek/mt8189/mt8189-reg.h`
Line range: 1-4364

## Scope

This chunk is the opening 4,364 lines of the MediaTek MT8189 ASoC register-definition header. It contains the SPDX/license header, include guard start, one small enum for memory interface pre-buffer sizes, and a large generated-style set of C preprocessor bitfield constants.

The chunk defines bit positions, unshifted masks, and shifted masks using the common `<FIELD>_SFT`, `<FIELD>_MASK`, and `<FIELD>_MASK_SFT` convention. It does not define executable functions, structs, inline helpers, register accessors, or the physical register address constants for these bitfield groups; the address constants appear later in the same header outside this chunk.

## APIs And Data Defined

- Public compile-time enum: `MT8189_MEMIF_PBUF_SIZE_32_BYTES`, `64_BYTES`, `128_BYTES`, `256_BYTES`, and `MT8189_MEMIF_PBUF_SIZE_NUM`.
- Top-level audio power and clock gates: `AUDIO_TOP_CON0` through `AUDIO_TOP_CON4` define power-down and clock-gate fields for MTKAIFV4, FM I2S, hardware gain blocks, side tone, CM0/CM1, PCM0, DL0 DAC/NLE/PREDIS, UL0/UL1 ADC, DMIC0/DMIC1, ETDM in/out, ASRC blocks, APLL tuners, and core audio clocks.
- Engine, sine generator, tuner, SPM, and monitor fields: `AUDIO_ENGEN_CON0*`, `AFE_SINEGEN_CON0..3`, `AFE_APLL1/2_TUNER_*`, reserve/config/monitor registers, and SPM request/ack bits for `DDREN`, infra, `VRF18`, `APSRC`, and `SRCCLKENA`.
- External and legacy serial interfaces: `AFE_CONNSYS_I2S_*` exposes I2S reset, clock polarity, loopback, mode, format, word length, source bypass, and enable fields. `AFE_PCM0_INTF_CON0/1` exposes PCM0 sync, bit/word length, master/slave, mode, format, loopback, BT/modem, and fixed-value settings.
- IRQ programming surface: global MCU/DSP/DSP2/SCP IRQ enables, status fields for IRQ0-IRQ26 and selected custom IRQs, common IRQ clear/miss-clear/count fields, per-IRQ `AFE_IRQ0_MCU_CFG0/1` through `AFE_IRQ26_MCU_CFG0/1`, custom IRQ0 config/counter fields, miss-flag monitors, and per-IRQ count monitors.
- Hardware gain blocks: shared `AFE_GAIN0..3` control, target, step, and current-value fields for gain enable, trigger, timeout, domain/rate selection, left/right targets, up/down step sizes, and current gain readback.
- ADDA downlink path: `AFE_ADDA_DL_*` covers DL source mode, saturation, output select, fade-in, mute/gain/source enables, per-channel gain, predis coefficients, SDM/DC compensation, SDM test/dither/auto-reset controls, DL monitors, and HBF/SCF tap configuration registers.
- NLE/DEM/side-tone/channel-merge blocks: DL NLE left/right configuration and monitors, NLE gain source selection, DEM/IDWA/scrambler/dither controls, side-tone filter control/coefficient/gain/monitor fields, and CM0/CM1 channel merge controls and monitors.
- ADDA uplink path: `AFE_ADDA_UL0_*` and `AFE_ADDA_UL1_*` define mostly identical UL source controls for DMIC/AMIC clocking, DMIC phase and two-wire mode, voice mode, IIR/ULCF enable, loopback, SDM level, source enable, gain/filter settings, sine/test inputs, debug counters, IIR coefficients, ULCF coefficient/config registers, and IP version monitors.
- Proximity and UL phase sync: proximity channel enables/selectors and `AFE_ADDA_ULSRC_PHASE_CON0..3` fields for UL0-UL3 and DMIC0/DMIC1 HCLK/FCLK phase selection, sync set bits, 1x enable selection, soft reset selection/enables, and FIFO channel selection.
- MTKAIF and MTKAIFV4 interfaces: MTKAIF0/1 monitor selectors, TX/RX protocol, bypass, clock inversion, sync word, FIFO response, voice/data mode, sync detection, delay controls, pad-top config, and MTKAIFV4 ADDA/ADDA6 TX/RX enable, input mode, channel enable, loopback, sync table, FIFO response, and monitor fields.
- ETDM interfaces: ETDM input blocks `ETDM_IN0/1_CON0..9` and monitors define enable, mode, format, bit/word/channel counts, relatch/domain, LRCK/BCK behavior, pinmux/output controls, masking/shifting, start-channel pairs, clock source/FS timing, AFIFO mode/reset/threshold, and monitor readback fields. ETDM output blocks `ETDM_OUT0/1/4_CON0..9` and monitors define the parallel output-side shape. The chunk ends at the start of `ETDM_0_3_COWORK_CON0`.

## Control Flow

There is no local runtime control flow. The header is a macro API used by MT8189 driver code to construct, mask, and decode MMIO register values.

Typical consuming flow is:

1. MT8189 ASoC source includes `mt8189-afe-common.h`, which includes this header.
2. Driver code chooses a register address constant from the later part of this header, such as `AFE_ADDA_DL_SRC_CON0`, `ETDM_IN0_CON0`, `ETDM_OUT0_CON0`, or `AFE_IRQ0_MCU_CFG0`.
3. Driver code combines fields from this chunk as `(value << FIELD_SFT)` and applies `FIELD_MASK_SFT` with `regmap_update_bits()`, `snd_soc_component_update_bits()`, DAPM supply declarations, or direct assembled writes.
4. Hardware state changes in the AFE, ADDA, MTKAIF, PCM/I2S, IRQ, clock, or ETDM block according to the programmed bits.

Examples visible in neighboring MT8189 code include `mt8189-dai-adda.c` using UL/DL source, MTKAIF, DMIC, SDM, and gain fields; `mt8189-dai-i2s.c` using ETDM in/out fields; `mt8189-dai-pcm.c` using PCM0 fields; and `mt8189-afe-clk.c` using audio clock and APLL tuner fields.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. Its constants describe mutable hardware state:

- Power/clock state for audio top, engine clocks, APLL tuners, DAC/ADC/DMIC/ETDM/PCM/ASRC-related gates.
- Serial interface state for PCM0, connsys I2S, MTKAIF0/1, MTKAIFV4, and ETDM in/out ports.
- Audio processing state for ADDA DL/UL sample-rate conversion, gain, mute, saturation, SDM, DC compensation, NLE, DEM, side-tone, channel merge, IIR coefficients, ULCF coefficient tables, and phase sync.
- Interrupt state for enable routing to MCU/DSP/DSP2/SCP, status bits, clear/miss-clear controls, sample-rate/domain selection, counters, and miss-flag monitors.

The main data invariant is numeric fidelity. A wrong `_SFT` or `_MASK_SFT` value compiles cleanly but can set or clear the wrong hardware field.

## Dependencies

- Included through `sources/linux/sound/soc/mediatek/mt8189/mt8189-afe-common.h`, which is used by MT8189 ASoC implementation files.
- Consumed by MT8189 driver code under `sources/linux/sound/soc/mediatek/mt8189/`, especially `mt8189-afe-clk.c`, `mt8189-dai-adda.c`, `mt8189-dai-i2s.c`, `mt8189-dai-pcm.c`, `mt8189-dai-tdm.c`, and `mt8189-afe-pcm.c`.
- Depends on Linux regmap and ASoC helper usage in consumers, but the header itself has no include dependency before these definitions.
- Address definitions for registers named in the comments, such as `AUDIO_TOP_CON0`, `AFE_ADDA_DL_SRC_CON0`, `ETDM_IN0_CON0`, `ETDM_OUT0_CON0`, `ETDM_0_3_COWORK_CON0`, and `AFE_IRQ0_MCU_CFG0`, are later in `mt8189-reg.h` outside this chunk.
- The hardware meaning is an MT8189 audio register contract. Similar field names appear in other MediaTek SoC headers, but values must be treated as MT8189-specific unless verified against hardware documentation or the generated source.

## Risks And Invariants

- Macro names are the public API. Renaming a field breaks consumers even when the numeric value is unchanged.
- Many fields are generic names reused for multiple sibling registers, for example UL0/UL1 IIR and ULCF coefficient macros, ETDM input/output template fields, and APLL tuner fields. In this chunk, repeated macro definitions are value-identical, so they do not create conflicting redefinitions; changing one instance without all matching instances would create compile warnings or semantic drift.
- Some templates intentionally share one set of field names across multiple register instances, such as `ETDM_IN0_CON0`/`ETDM_IN1_CON0` and `ETDM_OUT0_CON0`/`ETDM_OUT1_CON0`/`ETDM_OUT4_CON0`. Consumers must pair a generic field with the intended register address.
- Several fields are full-width `0xffffffff` payloads, not narrow bitfields. Consumers must not assume every `_MASK` is small or safe to combine with unrelated fields.
- The IRQ definitions are highly repetitive. Off-by-one errors in IRQ number, status bit, clear bit, or counter register selection can compile and only fail as lost, stuck, or misrouted interrupts.
- Power and clock polarity is not self-documenting. Fields named `PDN_*` are usually active power-down gates, while some clock/engine fields are enable bits; users must follow existing driver conventions rather than infer all fields as active-high enables.
- This header appears generated or vendor-derived. Manual cleanup or deduplication risks breaking alignment with the hardware register database and with later address definitions in the same file.

## Unresolved Cross-Chunk References

- The include guard and register bitfield definitions start here, but the closing `#endif` is outside this chunk.
- The physical register offset section begins later in the same file, after this chunk. Absolute MMIO addresses for all visible bitfield comments are unresolved within lines 1-4364.
- The chunk ends mid-definition of `ETDM_0_3_COWORK_CON0` after `ETDM_OUT0_SYNC_SEL_SFT`; its masks, additional ETDM output selection fields, and later cowork/connection fields continue in the next chunk.
- Later chunks define more MT8189 register field groups not visible here, including memory interfaces, interconnect/connection matrices, secure monitor fields, ASRC/GASRC, SoundWire phase, additional IRQ families, and `AFE_MAX_REGISTER`.
- The executable programming sequences, ordering constraints, reset delays, and runtime validation are in `.c` files such as `mt8189-dai-adda.c`, `mt8189-dai-i2s.c`, `mt8189-afe-clk.c`, and `mt8189-afe-pcm.c`; this chunk only supplies the field constants those paths use.
