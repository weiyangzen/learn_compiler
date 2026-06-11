# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h/chunk-352023d7986c-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h/chunk-352023d7986c-00002-of-00003_research.md` |
| 3 | 524288-641783 | `Docs/researches/chunks/sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h/chunk-352023d7986c-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-352023d7986c-00001-of-00003`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h`

Partial header defining MT8189 audio register bitfields for a MediaTek ASoC driver. This chunk contains no functions and no register addresses; it is a macro catalogue for programming memory-mapped audio hardware blocks.

Important symbols include `MT8189_MEMIF_PBUF_SIZE_*` enum values for memory-interface prebuffer sizing, plus repeated bitfield triplets of the form `*_SFT`, `*_MASK`, and `*_MASK_SFT`. Covered hardware areas include top audio power/clock gating, engine clock enable, sine generator, APLL tuners, SPM resource requests, CONNSYS I2S, PCM0, MCU/DSP/SCP IRQ enable/status/config/count monitors, gain blocks, ADDA downlink/uplink SRC and filters, NLE gain control, sidetone, channel merge, MTKAIF/MTKAIFv4, audio pad top, and ETDM in/out interfaces.

Dependencies are intentionally minimal: the visible chunk has only an include guard and does not include kernel headers. Its integration role is to provide constants to other MT8189 driver files that perform register writes, likely via regmap-style masked updates. The macro values are hardware ABI: changing a shift or mask changes the bits written to the SoC.

Risks and maintenance notes:
- The header uses many global preprocessor names with repeated definitions, often intentionally identical across related registers, such as UL0/UL1, ETDM input/output monitor fields, and generic full-register masks. This is fragile because a future non-identical reuse would silently affect all call sites after preprocessing.
- Several masks use expressions like `(0x1 << 31)`. In C, shifting a signed `int` into bit 31 can be problematic; kernel code often tolerates this pattern, but `BIT(31)` or unsigned constants would be safer.
- Some visible names appear misspelled or hardware-spec-derived, e.g. `INVAILD`, `POSTIVEGAIN`; callers must match these exact macro names.
- The chunk ends mid-definition at `ETDM_0_3_COWORK_CON0`, so the coworking ETDM section and file footer are not visible here.

Study notes: read this as a hardware reference binding, not business logic. To understand behavior, map each register-comment block to its users in driver code, especially enable/reset sequences, IRQ setup, ADDA path setup, MTKAIF sync setup, and ETDM format configuration.

### Chunk 2: `chunk-352023d7986c-00002-of-00003`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h`

Partial chunk of a MediaTek MT8189 ASoC register header. It defines preprocessor bitfield metadata for AFE/audio registers: each field generally has a shift macro (`*_SFT`), an unshifted mask (`*_MASK`), and a shifted mask (`*_MASK_SFT`) suitable for `regmap_update_bits()`-style register programming.

Important visible register groups include ETDM cowork routing, DPTX/TDM/HDMI output control, CBIP bus/interconnect monitoring, MEMIF setup, many playback DMA memory interfaces (`DL0`-`DL8`, `DL23`-`DL25`, `DL_24CH`), many capture/upload memory interfaces (`VUL0`-`VUL10`, `VUL24`, `VUL25`, `VUL_CM0/1`), ETDM input memory interfaces, and secure/protection/domain sideband controls.

Key configuration patterns:
- DMA base/current/end address fields split into MSB registers with 9-bit masks and low/base registers commonly using `ADDR_SFT 4` plus `0xfffffff` masks, indicating address alignment handling.
- Playback `DL*_CON0` fields expose enable (`*_ON`), sample-rate/domain selection (`*_SEL_FS`, `*_SEL_DOMAIN`), burst length, buffer clear, mono, normal mode, alignment, and HD mode.
- Capture `VUL*_CON0` fields mirror many DL controls but use buffer-full clearing and write/sign/mono controls.
- `VUL_CM*` and `ETDM_IN*` controls use a different packed format with channel-shift, force-mask, ultra threshold, AXI request length, sign extension, agent free-run, and odd/even interrupt flags.
- Secure registers map non-secure/secure read-write enables, secure-engine bits per memory interface, `HPROT` sideband bits, and per-interface `HDOMAIN` fields.

Dependencies are implicit: this header provides constants only. The visible chunk has no functions, structs, includes, or direct register I/O. Its consumers must supply the actual register offsets, regmap/MMIO access, ALSA SoC DAI/memif logic, and semantic values for fields like sample-rate selectors or domains.

Integration role is low-level hardware binding: these names are the ABI-like contract between the MT8189 audio driver and the SoC register map. Incorrect shifts or masks can misconfigure DMA engines, audio routing, security attribution, or bus protection.

Risks and oddities visible in the chunk:
- The chunk starts mid-definition (`T0_SYNC_SEL_SFT 4`), so earlier context is missing.
- Some names look typo-prone or generated: `DL2_BASE__ADDR_MSB`, `DL_24CH_BASE__ADDR_MSB`, `VU25_HDOMAIN` missing `L`, and `SIDEBAN` missing final `D`.
- Generic macros such as `RESERVED_01_SFT`, `MEM_REQ_PENDING_SFT`, `BUF_FULL_SFT`, and `AFE_DOMAIN_SIDEBAN*_MON_*` are repeated for multiple register comments. Identical redefinitions may compile, but reused names reduce register-specific clarity and can become hazardous if fields diverge.
- Macros like `(0x1 << 31)` use plain integer literals rather than `BIT(31)`/unsigned forms, which can be risky in C constant evaluation depending on type width and compiler diagnostics.
- Full-width masks use `(0xffffffff << 0)`, which is redundant but consistent with the generated field style.

Study notes: read this as a generated register-field catalog, not business logic. Group related fields by register comment first, then by shared memif family (`DL`, `VUL`, `ETDM_IN`). When changing code that uses these macros, verify the target register offset separately; this chunk only defines bit positions, not register addresses or valid enum values.

### Chunk 3: `chunk-352023d7986c-00003-of-00003`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-reg.h`

This chunk is the tail of a MediaTek MT8189 ASoC register definition header. It contains preprocessor constants for AFE register bitfields and register offsets used by low-level audio driver code to program memory interfaces, routing, secure audio paths, sample-rate converters, IRQs, and monitor/debug registers.

Important visible symbols include:

- Secure SRAM access fields:
  - `SRAM_WRITE_EN*_NS`, `SRAM_READ_EN*_NS`
  - `SRAM_WRITE_EN*_S`, `SRAM_READ_EN*_S`
  - These define per-bank read/write enable bits for non-secure and secure SRAM access.
- Secure/non-secure connection masks:
  - `AFE_SE_CONN_INPUT_MASK0..7`
  - `AFE_NON_SE_CONN_INPUT_MASK0..7`
  - `AFE_SE_CONN_OUTPUT_SEL0..7`
  - Bitfields cover wide input/output routing masks, mostly full 32-bit masks.
- GASRC/ASRC controls:
  - `AFE_GASRC0_NEW_CON0..14`
  - `AFE_GASRC0_NEW_IP_VERSION`
  - Fields such as `ASM_ON`, `CHSET_ON`, `CHSET0_IIR_EN`, `CHSET0_IFS_SEL`, `CHSET0_OFS_SEL`, `CALI_EN`, `FREQ_CALI_RESULT`, and coefficient SRAM access symbols describe a general/sample-rate-converter programming interface.
- Register offset map:
  - Starts at `AUDIO_TOP_CON0 0x0`
  - Extends through many AFE blocks: top control, PCM, gain, ADDA DL/UL, DMIC, MTKAIF, ETDM, TDM/HDMI, connection matrix, memif, secure registers, ASRC/GASRC, SoundWire phase controls, and IRQ blocks.
- Global limits/status helpers:
  - `AFE_MAX_REGISTER AFE_CUSTOM_IRQ_MCU_DSP_WLA_EN`
  - `AFE_IRQ_STATUS_BITS 0x7FFFFFF`
  - `AFE_IRQ_CNT_SHIFT 0`
  - `AFE_IRQ_CNT_MASK 0xffffff`

Dependencies are implicit: this header is intended for C driver code using Linux kernel register access helpers such as regmap/MMIO updates. The constants are raw `#define`s only; no functions, structs, or includes are visible in this chunk. Callers are expected to combine `*_MASK`, `*_SFT`, and `*_MASK_SFT` with register writes or updates.

Integration role: this file is the ABI-like hardware contract between the MT8189 audio driver and the AFE hardware register layout. Other MT8189 sound driver files likely include it to configure clocks, audio routing, memory DMA buffers, interrupt cadence, secure path isolation, codec interfaces, and debug monitors. Offset accuracy is critical because these values directly address MMIO registers.

Risks and gotchas:

- The chunk begins mid-definition, so the first visible `14` appears to be the tail of an earlier macro and cannot be interpreted alone.
- Many constants are generated-style and repetitive; copy/paste or generation errors would be hard to spot manually.
- Register offsets are hardware-specific and must match the MT8189 datasheet exactly.
- Several masks use `0xffffffff << 0`; callers should ensure the target type is unsigned 32-bit where necessary.
- `AFE_MAX_REGISTER` is set to the final visible IRQ/DSP WLA enable register, so adding registers later requires updating this bound.
- Secure/non-secure SRAM and connection-mask fields are security-sensitive; wrong bit usage could expose or block protected audio paths.

Study notes: treat this header as a register map, not business logic. When tracing behavior, search for these macros in driver implementation files to see which paths actually use each block. Pay special attention to memif offsets, IRQ config registers, secure AFE registers around `0x5620..0x5850`, and GASRC/ASRC controls around `0x7800..0x797c`, since those are the most operationally meaningful areas visible in this chunk.
