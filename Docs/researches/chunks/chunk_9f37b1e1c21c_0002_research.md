# Chunk Research: chunk_9f37b1e1c21c_0002

Source: `sources/linux/sound/soc/mediatek/mt8189/mt8189-reg.h`
Line range: 4365-8769

## Scope

This chunk is a register bitfield macro block for the MediaTek MT8189 ASoC audio front end. It does not define executable functions or data structures. Its public API surface is the C preprocessor names used by the rest of the driver with `regmap_write()` and `regmap_update_bits()`.

The range begins in the middle of `ETDM_0_3_COWORK_CON0` bitfields and ends in the middle of `AFE_SECURE_SRAM_CON0`; both boundaries depend on adjacent chunks for complete register coverage.

## APIs and Macro Surface

The chunk defines shift, unshifted mask, and shifted mask triples for many hardware registers:

- `*_SFT`: bit offset used when composing field values.
- `*_MASK`: unshifted field width.
- `*_MASK_SFT`: field mask already shifted into register position, commonly passed as the `mask` argument to `regmap_update_bits()`.

Major register groups visible in this chunk:

- ETDM cowork routing:
  - Tail of `ETDM_0_3_COWORK_CON0`.
  - Complete `ETDM_0_3_COWORK_CON1`.
  - Start of `ETDM_4_7_COWORK_CON0`.
  - These fields select data, sync, and slave/master routing among ETDM input and output blocks.
- DisplayPort/HDMI/TDM output:
  - `AFE_DPTX_CON`, `AFE_DPTX_MON`.
  - `AFE_TDM_CON1`, `AFE_TDM_CON2`, `AFE_TDM_CON3`, `AFE_TDM_OUT_MON`.
  - `AFE_HDMI_CONN0`, HDMI buffer base/current/end registers, and `AFE_HDMI_OUT_CON0`.
- CBIP/interconnect controls and monitors:
  - `AFE_CBIP_CFG0`, slave decoder monitor registers, and slave mux monitor controls.
- Memory interface control blocks:
  - `AFE_MEMIF_CON0`, `AFE_MEMIF_ONE_HEART`.
  - Playback/download MEMIFs: `AFE_DL0` through `AFE_DL8`, `AFE_DL_24CH`, `AFE_DL23`, `AFE_DL24`, `AFE_DL25`.
  - Capture/uplink MEMIFs: `AFE_VUL0` through `AFE_VUL10`, `AFE_VUL24`, `AFE_VUL25`, `AFE_VUL_CM0`, `AFE_VUL_CM1`.
  - ETDM input MEMIFs: `AFE_ETDM_IN0`, `AFE_ETDM_IN1`.
  - Per-channel monitor fields for VUL and DL 24-channel paths.
- Secure/protection controls:
  - `AFE_SRAM_BOUND`.
  - `AFE_SECURE_CON0`, `AFE_SECURE_CON1`.
  - `AFE_SE_SECURE_CON0` through `AFE_SE_SECURE_CON3`.
  - `AFE_SE_PROT_SIDEBAND0` through `AFE_SE_PROT_SIDEBAND3`.
  - `AFE_SE_DOMAIN_SIDEBAND0` through `AFE_SE_DOMAIN_SIDEBAND9`.
  - Sideband monitor registers.
  - `AFE_SECURE_CONN0`, `AFE_SECURE_CONN_ETDM1`, `AFE_SECURE_CONN_ETDM2`.
  - First part of `AFE_SECURE_SRAM_CON0`.

The actual register address macros for these named registers are not in this chunk; they appear later in the same header. For example, searched references show addresses for `ETDM_0_3_COWORK_CON0`, `AFE_DPTX_CON`, `AFE_TDM_CON1`, `AFE_CBIP_CFG0`, `AFE_HDMI_OUT_CON0`, secure sideband registers, and `AFE_SECURE_SRAM_CON0` in later lines of `mt8189-reg.h`.

## Control Flow

There is no runtime control flow in this chunk. It supports runtime control flow in sibling driver files by providing symbolic bit positions.

Visible downstream usage includes:

- `mt8189-dai-i2s.c` configures ETDM cowork routing:
  - `ETDM_IN0_SLAVE_SEL_*` on `ETDM_0_3_COWORK_CON0`.
  - `ETDM_IN1_SLAVE_SEL_*` on `ETDM_0_3_COWORK_CON1`.
  - `ETDM_OUT0_SLAVE_SEL_*` and `ETDM_OUT1_SLAVE_SEL_*` on `ETDM_0_3_COWORK_CON0`.
- `mt8189-dai-tdm.c` configures TDM/DPTX/HDMI paths:
  - Writes `AFE_TDM_CON1` using `LEFT_ALIGN_SFT`, `WLEN_SFT`, `CHANNEL_NUM_SFT`, `CHANNEL_BCK_CYCLES_SFT`, and `LRCK_TDM_WIDTH_SFT`.
  - Updates `AFE_DPTX_CON` using `DPTX_CHANNEL_ENABLE_*`, `DPTX_CHANNEL_NUMBER_*`, `DPTX_16BIT_*`, and `DPTX_ON_*`.
  - Writes `AFE_TDM_CON2` using `ST_CH_PAIR_SOUT0..3_SFT`.
  - Updates `AFE_HDMI_OUT_CON0` using `HDMI_CH_NUM_*` and `HDMI_OUT_ON_*`.
- `mt8189-afe-pcm.c` uses:
  - `AFE_CBIP_CFG0` with a literal mask/value for the low bit.
  - `AFE_MEMIF_CON0` with `CPU_HD_ALIGN_*`.

Most MEMIF and secure/protection fields in this chunk are declarations only in the observed local searches; their runtime users may be in other chunks, generated tables, downstream vendor code, or not yet wired into this subset.

## State and Data Model

The state represented by this chunk is hardware register state:

- Routing state: ETDM cowork fields decide which ETDM masters, slaves, data lanes, and sync sources are connected.
- Stream format state: TDM, HDMI, DPTX, and MEMIF controls encode enable bits, channel counts, word lengths, alignment, HD mode, min/max burst length, sample-rate domain selection, and buffer size.
- DMA pointer state: each MEMIF has base, current, and end pointer fields. Many base/end low registers start at bit 4 with separate MSB registers, implying alignment requirements and extended address width.
- FIFO/buffer monitor state: repeated `BUF_EMPTY`, `BUF_FULL`, `MEM_REQ_PENDING`, `MEM_ADDR_DIFF`, and sync-agent/memory flags expose live MEMIF status.
- Security state: secure/non-secure read/write enables, secure engine enable bits, HPROT bits, HDOMAIN values, and secure connection masks define access control and sideband attributes for playback, capture, ETDM, TDM, SPDIF, HDMI, and SRAM.

The repeated MEMIF pattern is consistent across DL/VUL/ETDM_IN instances:

- `*_BASE_MSB`, `*_BASE`, `*_CUR_MSB`, `*_CUR`, `*_END_MSB`, `*_END`.
- Optional `*_RCH_MON` and `*_LCH_MON`.
- `*_CON0` with an enable bit near bit 28 and format/buffer/domain controls below it.
- `*_MON0` with generic monitor field names reused across instances.

## Dependencies

Compile-time dependencies:

- This header depends only on the C preprocessor. It uses integer constants and left shifts; no types or functions are introduced in this chunk.
- Consumers must include this header before using the bitfield names.

Runtime dependencies through consumers:

- Linux regmap API: consumers pass `*_MASK_SFT` masks and shifted values to `regmap_update_bits()`.
- ALSA SoC driver paths in the MT8189 directory use these macros to program audio hardware.
- Correct behavior depends on matching these macro names to later register-address macros in the same header and to actual silicon register layout.

Cross-file dependencies observed:

- `mt8189-dai-tdm.c` depends on TDM, DPTX, and HDMI field definitions from this chunk.
- `mt8189-dai-i2s.c` depends on ETDM cowork field definitions from this chunk.
- `mt8189-afe-pcm.c` depends on `AFE_MEMIF_CON0` field definitions and direct register names associated with this chunk.

## Risks and Oddities

- Duplicate macro names are intentionally or accidentally reused for monitor fields. Examples include `BUF_EMPTY_*`, `BUF_FULL_*`, `ENABLE_SYNC_MEM_*`, `ENABLE_SYNC_AGENT_*`, `MEM_ADDR_DIFF_*`, `MEM_REQ_PENDING_*`, `MEM_HW_WEN_*`, and several `AFE_DOMAIN_SIDEBAN*_MON_*` names. Because C macros are global within a translation unit, this is only safe when duplicate definitions are textually identical; any future per-register variation would trigger redefinition warnings or silently hide intended specificity.
- Generic names such as `RESERVED_01_*` and `RESERVED_02_*` are also reused. They are poor public macro names because they carry no register prefix and can collide with other chunks.
- The monitor sideband block appears to use repeated macro names under different register comments. For example, `AFE_DOMAIN_SIDEBAN0_MON_*` appears under both protection/domain monitor comments and later domain sideband monitor comments. The spelling is `SIDEBAN`, not `SIDEBAND`, which must be preserved for existing consumers but is easy to mistype.
- There is an apparent naming inconsistency in `AFE_SE_DOMAIN_SIDEBAND6`: `VU25_HDOMAIN_*` lacks the `L` used by nearby `VUL25` naming. This may mirror an upstream generated header or may be a typo. A consumer expecting `VUL25_HDOMAIN_*` would not compile.
- Chunk boundaries split register definitions. The first visible lines continue `ETDM_0_3_COWORK_CON0` from the previous chunk; this chunk does not include the opening register comment. The final visible lines stop inside `AFE_SECURE_SRAM_CON0`; the rest of that register and following secure SRAM definitions are in the next chunk.
- Address macros are separated from field macros later in the same header. Researching only this chunk cannot verify every field comment against its address define.
- Many fields are security-sensitive. Incorrect values for secure/non-secure read/write enables, HPROT, HDOMAIN, or secure connection masks could expose protected audio paths or block legitimate DMA access.
- DMA base/end fields use split MSB/low fields and low-register shifts such as bit 4 for many base/end addresses. Consumers must preserve alignment and combine high/low address bits correctly.

## Unresolved Cross-Chunk References

- The complete `ETDM_0_3_COWORK_CON0` definition starts before line 4365. Earlier fields such as output data/sync selectors are only partly visible at this chunk boundary.
- `AFE_SECURE_SRAM_CON0` continues after line 8769; read/write enable fields for lower SRAM slots continue beyond this range, followed by `AFE_SECURE_SRAM_CON1` and likely related secure SRAM controls.
- Register address definitions for all field groups are later in `mt8189-reg.h`, outside this chunk. These are needed to fully map bitfields to offsets.
- Many `DL*`, `VUL*`, `ETDM_IN*`, secure, HPROT, and HDOMAIN field macros are not used by the searched local driver snippets. Their consumers may be elsewhere in the oversized file, outside the requested line range, or in downstream code not present in this subset.
- The file-wide include guards, license header, enum definitions, and surrounding macro conventions are outside this chunk and should be considered by the final per-file report.
