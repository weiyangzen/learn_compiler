# Chunk Research: chunk_d20b69a9aede_0003

Source path: `sources/linux/sound/soc/mediatek/mt8189/mt8189-reg.h`
Line range: 8770-10773

## Scope

This chunk is a macro-only section of the MediaTek MT8189 AFE register header. It contains no functions, structs, enums, storage definitions, or executable statements. Its API surface is entirely C preprocessor constants for register bit positions, bit masks, shifted masks, register offsets, and final register-map limits.

The range starts in the middle of the `AFE_SECURE_SRAM_CON0` non-secure SRAM access bitfield family, then defines `AFE_SECURE_SRAM_CON1`, secure/non-secure connection mask fields, secure output-select fields, monitor masks, `AFE_GASRC0_NEW_*` bitfields, and the main AFE register offset map from `AUDIO_TOP_CON0` through IRQ/custom IRQ registers. It ends with `AFE_MAX_REGISTER`, IRQ status/count helper constants, and the header `#endif`.

## APIs And Data Defined

- Secure SRAM access field macros:
  - Lines 8770-8811 finish `SRAM_READ_EN*_NS` and `SRAM_WRITE_EN*_NS` masks for non-secure SRAM access bits 0-7; bits 8-15 are before this chunk.
  - Lines 8814-8909 define `SRAM_READ_EN*_S` and `SRAM_WRITE_EN*_S` for secure SRAM access bits 0-15.
  - Each field uses the local convention `<FIELD>_SFT`, `<FIELD>_MASK`, and `<FIELD>_MASK_SFT`.
- Secure connection mask field macros:
  - `AFE_SE_CONN_INPUT_MASK0..7` expose full-width `SECURE_INTRCONN_I*` masks for input ranges `I0_I31` through `I224_I256`.
  - `AFE_NON_SE_CONN_INPUT_MASK0..7` expose matching full-width `NORMAL_INTRCONN_I*` masks for non-secure input ranges.
  - `AFE_SE_CONN_OUTPUT_SEL0..7` expose full-width `SECURE_INTRCONN_O*` masks for output ranges `O0_O31` through `O224_O256`.
- Monitor-mask field macros:
  - Full-width monitor fields are defined for `AFE_PCM0_INTF_CON1_MASK_MON`, `AFE_PCM0_INTF_CON0_MASK_MON`, `AFE_CONNSYS_I2S_CON_MASK_MON`, `AFE_MTKAIF0_CFG0_MASK_MON`, `AFE_MTKAIF1_CFG0_MASK_MON`, `AFE_ADDA_UL0_SRC_CON0_MASK_MON`, and `AFE_ADDA_UL1_SRC_CON0_MASK_MON`.
  - The offset map later includes a nearby but not identical monitor subset: `AFE_PCM0_INTF_CON1_MASK_MON`, `AFE_CONNSYS_I2S_CON_MASK_MON`, MTKAIF monitors, `AFE_ADDA_UL0_SRC_CON0_MASK_MON`, and DMIC mask monitors.
- `AFE_GASRC0_NEW_*` field macros:
  - `AFE_GASRC0_NEW_CON0` defines ASRC/GASRC enable and channel-set control bits such as `ONE_HEART`, short-delay coefficient selection, output 16-bit mode, IIR history clear, mono mode, output/input sample-rate selectors, IIR enable/stage, stream clear, channel-set enable, coefficient SRAM control, and ASM enable.
  - `AFE_GASRC0_NEW_CON1..4` define 24-bit `ASM_FREQ_0..3` values.
  - `AFE_GASRC0_NEW_CON5..14` define calibration/source selection, soft reset, frequency calibration control/status, denominator/result registers, coefficient SRAM data/address, ring debug readout, and auto-reset thresholds.
  - `AFE_GASRC0_NEW_IP_VERSION` exposes a full-width IP version field.
- Register offset macros:
  - Lines 9246 onward begin a flat MMIO offset map. Top-level audio, sine generator, APLL tuner, SPM/VCORE/VLP, CONNSYS I2S, PCM, gain, ADDA playback, downlink filters, downlink ADC/SDM, CM, uplink ADDA/DMIC, phase clock, MTKAIF, pad, ETDM, TDM/HDMI, connection matrix, memory interface, secure, ASRC/GASRC, SoundWire phase, and IRQ blocks are all assigned byte offsets.
  - Repeated families include `AFE_GAIN0..3`, `AFE_ADDA_DMIC0/1`, `ETDM_IN0/1`, `ETDM_OUT0/1/4`, `AFE_CONN###_*`, `AFE_DL*`, `AFE_VUL*`, `AFE_GASRC0..4`, and several IRQ banks.
  - The register-offset API is consumed directly by regmap callers; e.g. `AFE_IRQ_MCU_EN`, `AFE_IRQ_MCU_STATUS`, `AFE_IRQ0_MCU_CFG0`, and `AFE_MAX_REGISTER` are referenced by the MT8189 PCM driver.
- Final helper constants:
  - `AFE_MAX_REGISTER` aliases `AFE_CUSTOM_IRQ_MCU_DSP_WLA_EN`, making the final visible IRQ enable register the declared regmap ceiling.
  - `AFE_IRQ_STATUS_BITS` is `0x7FFFFFF`, limiting common IRQ status handling to 27 bits.
  - `AFE_IRQ_CNT_SHIFT` and `AFE_IRQ_CNT_MASK` define a 24-bit IRQ counter field.

## Control Flow

There is no direct C control flow in this range. Runtime behavior occurs when other driver files include this header and pass these constants to `regmap_read()`, `regmap_write()`, or `regmap_update_bits()`.

The visible integration paths are:

- Regmap setup in `mt8189-afe-pcm.c` uses `AFE_MAX_REGISTER` as `.max_register` and `.num_reg_defaults_raw`, so the final offset defined here shapes the addressable cache/register window for the whole AFE block.
- The MT8189 volatile-register callback lists selected offsets from this chunk, including monitor registers, `AFE_GASRC0_NEW_CON*`, IRQ enable/configuration registers, and selected memory-interface control registers. Those choices determine which hardware state bypasses or refreshes regcache.
- The IRQ handler reads `AFE_IRQ_MCU_EN`, `AFE_CUSTOM_IRQ_MCU_EN`, `AFE_IRQ_MCU_STATUS`, and `AFE_CUSTOM_IRQ_MCU_STATUS`, then masks status values with `AFE_IRQ_STATUS_BITS` before dispatching active audio IRQs.
- ADDA/DMIC code uses offset constants such as `AFE_ADDA_DMIC0_SRC_CON0`, `AFE_ADDA_DMIC1_SRC_CON0`, and DMIC IIR coefficient offsets for capture path setup and DAPM supplies.
- DAPM route definitions use `AFE_CONN###_*` offsets from this register map together with connection bitfield constants defined elsewhere in the same header.

## State And Data Effects

- The chunk itself creates no runtime state and has no direct side effects.
- These macros describe mutable MMIO hardware state in the MT8189 audio front end:
  - Secure SRAM and secure-connection registers control secure versus normal access paths for SRAM and AFE interconnect inputs/outputs.
  - Monitor registers expose readback or mask-observation state for secure policy and selected audio interfaces.
  - GASRC fields control sample-rate conversion, calibration, coefficient SRAM access, soft reset, and hardware status readout.
  - Register offsets define stateful blocks for PCM, I2S/CONNSYS, gains, ADDA playback/capture, DMIC capture, MTKAIF, ETDM/TDM/HDMI, connection matrix routing, memory FIFOs, secure sideband, ASRC/GASRC, SoundWire phase, and IRQ generation.
- The memory-interface families (`AFE_DL*`, `AFE_VUL*`, ETDM/HDMI memif offsets) define base/current/end pointers, control registers, channel monitors, and memory upper-bound registers. Correct programming affects DMA buffer boundaries and audio data movement.
- IRQ offsets and helper masks define which interrupts are enabled for MCU/DSP/SCP domains, how status is read, and how counter fields are interpreted.

## Dependencies

- Consumers depend on Linux kernel regmap APIs and ASoC MediaTek driver code that include this header.
- The register offsets are meaningful relative to the AFE base MMIO address owned by the MT8189 platform driver; this chunk does not define the base address.
- Bitfield macros depend on hardware naming and register layout generated or transcribed from the MT8189 AFE specification. Their values must match silicon.
- The chunk depends on earlier lines of `mt8189-reg.h` for:
  - The include guard start and the final `#endif` context.
  - Many bitfield constants for top/audio/ADDA/DMIC/ETDM/connection registers whose offsets appear here.
  - The first half of `AFE_SECURE_SRAM_CON0` non-secure SRAM access fields.
- Downstream code depends on the exact macro names rather than typed wrappers; renames or offset changes break compile-time references or silently retarget MMIO.

## Risks And Invariants

- The register map must remain 4-byte aligned. Regmap is configured with a 4-byte stride, and every offset in this chunk follows that convention.
- `AFE_MAX_REGISTER` is a critical boundary. If a new later register is added without updating this alias, regmap may reject or fail to cache accesses beyond the declared range; if it is set too high, the default cache size grows unnecessarily.
- `AFE_IRQ_STATUS_BITS` gates interrupt dispatch. A wrong mask can drop valid IRQs or report reserved bits as active IRQs.
- Full-width masks such as `0xffffffff << 0` rely on the target type width used by consumers. They are conventional in this header but should be used through unsigned/regmap-style values to avoid signedness surprises in new code.
- Repeated register families are easy to mis-edit. Numeric suffixes in `AFE_CONN###_*`, `AFE_DL*`, `AFE_VUL*`, `AFE_GASRC*`, and IRQ banks must stay synchronized with hardware block numbering and offset spacing.
- Secure SRAM/interconnect fields are security-sensitive. Accidentally using secure masks in normal paths, or normal masks in secure paths, could expose or block audio SRAM/interconnect access across expected security domains.
- Memory-interface base/current/end registers are paired state. Consumers must preserve MSB/low-word relationships and update base/end/control sequencing consistently outside this header.
- Some monitor and status registers are read-only or volatile in practice. Treating them as cached writable registers can stale-read hardware state or generate invalid writes.

## Unresolved Cross-Chunk References

- The chunk starts at line 8770 inside `AFE_SECURE_SRAM_CON0`; non-secure SRAM bits 8-15 and the register comment/header are in the previous chunk.
- Many offset constants defined here point to bitfield macros outside this line range, including top clock gates, PCM/ADDA/DMIC/ETDM fields, connection-matrix bit names, and IRQ enable/status field masks.
- `AFE_ASRC_NEW_CON0..14` offsets are present, but the ASRC field definitions are before this chunk; only GASRC0 field definitions are visible here.
- GASRC1 through GASRC4 offsets are present, but this chunk only defines `AFE_GASRC0_NEW_*` bitfields. Consumers may intentionally reuse GASRC0-style field names for sibling instances, but that relationship is not proven by this chunk alone.
- The volatile-register allowlist in `mt8189-afe-pcm.c` includes only selected offsets from this range; the full rationale for volatile versus cached registers is outside this header.
- Hardware sequencing for secure-domain setup, memif pointer updates, ASRC/GASRC calibration, and IRQ acknowledgement is not documented in this macro-only chunk and must be recovered from adjacent driver code or the MT8189 register specification.
