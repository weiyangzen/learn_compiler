# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h/chunk-285d1cf94098-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h/chunk-285d1cf94098-00002-of-00003_research.md` |
| 3 | 524288-693409 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h/chunk-285d1cf94098-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-285d1cf94098-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`

Partial view of a large register-description header for AMD DCE 6.0 display hardware. The file is pure preprocessor data: for each register field it defines a `__MASK` and matching `__SHIFT`, giving C code a symbolic way to pack/unpack MMIO bitfields. The header guard is `DCE_6_0_SH_MASK_H`; there are no functions, types, or tests in this chunk.

Important symbol families visible here:
- `AFMT_*`: audio/infoframe and HDMI/DP packet fields such as IEC-60958 channel status, AVI/MPEG infoframes, audio CRC/test/ramp control.
- `AUX_*`, `AUXN_*`, `AUXP_*`: DisplayPort AUX channel arbitration, PHY TX/RX timing, interrupts, low-speed transactions, impedance calibration, and software/LS status.
- `AZALIA_*`: HDA/Azalia controller, codec, pin, stream, DTO, descriptor, and sink-information bitfields for HDMI/DP audio integration.
- `CRTC*`, `CUR_*`, `D[1-6]VGA_*`: core display timing, blanking, stereo/3D, cursor, VGA compatibility, interrupts, and snapshot/debug controls.
- `BL_*`, `DC_ABM1_*`: backlight PWM and adaptive backlight management/histogram/luma configuration.
- `DAC_*`, `BPHYC_*`: analog DAC enable/calibration/debug/control fields.
- `DCCG_*`, `DCFE*_*`, `DC_GPIO_*`, `DCDEBUG_*`: clock generation/gating, frontend resets, GPIO/DDC/AUX pad muxing, and debug-output routing.

Dependencies and integration role:
- This header depends only on the C preprocessor, but it is meaningful only when paired with register-address headers and MMIO read/modify/write code elsewhere.
- The naming convention implies consumers do bitfield composition like `(value << FIELD__SHIFT) & FIELD_MASK` and extraction like `(reg & FIELD_MASK) >> FIELD__SHIFT`.
- It is ABI/binary-tooling relevant in the hardware sense: these constants encode the software-visible register contract for the DCE 6.0 block. Any mismatch changes programmed bit positions and can break display/audio bring-up.

Risks and maintenance concerns:
- No type safety or bounds checking: callers can shift oversized values into fields and silently clobber adjacent bits.
- The file is extremely broad and repetitive, which makes manual review difficult and increases copy/paste or spec-sync risk.
- Some fields intentionally share masks under different semantic names (`AUX_*_PENDING_USE_AUX_REG_REQ` vs `*_USE_AUX_REG_REQ`, multiple Azalia variants), so readers must pay attention to register context, not just suffixes.
- Literal style uses `L`-suffixed constants; consumers need ordinary kernel bitwise discipline to avoid signedness/width mistakes.
- This chunk is incomplete and ends mid-definition (`DC_GPIO_GENLK_MASK__...`), so any study of a specific register family needs the remaining chunks.

Study notes:
- Treat the file as a hardware dictionary, not logic. Read by prefix family, not linearly.
- The repeating `REGISTER__FIELD_MASK` / `REGISTER__FIELD__SHIFT` pattern is the core abstraction; once learned, the rest is taxonomy.
- For focused research, cluster by subsystem: AFMT/Azalia for audio transport, AUX/DDC/GPIO for link management, CRTC/CUR/VGA for scanout timing, ABM/PWM for brightness, DCCG/DCFE for clock/reset plumbing.
- The structure strongly suggests generated output from a register database rather than handwritten source; if so, upstream edits should usually happen at the generator/spec level, not by manual patching here.

### Chunk 2: `chunk-285d1cf94098-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`

Partial view of a generated AMD DCE 6.0 register bitfield header. This chunk is a dense catalog of `#define` constants mapping register fields to bit `MASK` and `SHIFT` values, intended for low-level display-engine register programming rather than control-flow logic.

Important symbols and visible groupings:
- GPIO and pad control: `DC_GPIO_*` blocks for genlock, HPD, I2C pads, power-sequencing, sync pads, and pad strength. These expose per-pin enable/mask/pull-up/powerdown/receive bits.
- HPD / interrupt plumbing: `DC_HPD[1-6]_*`, `DISP_INTERRUPT_STATUS*`, and `DMCU_INTERRUPT_*` define hotplug debounce, RX interrupt, status/ack, and interrupt fanout bits across multiple display pipes.
- I2C engines: `DC_I2C_*`, `DC_I2C_DDC[1-6|VGA]_*`, and `GENERIC_I2C_*` cover arbitration, transactions, status, timing, EDID-detect, and interrupt control for both DDC and generic GPIO-backed I2C.
- Clock/power/reset domains: `DCI_*`, `DCO_*`, `DMCU_*`, `DMIF_*`, `DPG_*`, `DISPCLK_*`, `DENTIST_*` describe clock gating, memory power states, light sleep, soft reset, and watermark/DPM/stutter policy bits.
- Display pipe blocks: `GRPH_*`, `FMT_*`, `DCP_*`, `DC_LUT_*`, `GAMUT_REMAP_*`, `DEGAMMA_*`, `DENORM_*` define surface layout, flips, LUT/CRC/dither/formatting, color pipeline, and graphics tiling/compression settings.
- Output/transport blocks: `DIG_*`, `DP_*`, `DVO_*`, `HDMI_*`, `DOUT_*`, `DCIO_*` provide digital backend/frontend selection, DP link/training/MST/secondary-packet fields, DVO/HDMI packet/audio/framing controls, and debug/status registers.
- Compression/memory clients: `FBC_*` and `GRPH_COMPRESS_*` expose frame-buffer compression controls, LUTs, debug CSR access, error handling, and compressed-surface addressing.

Dependencies and integration role:
- This header has no executable logic; it is a compile-time ABI surface for MMIO programming.
- It depends conceptually on matching register-address definitions elsewhere in the ASIC register set; these macros only become meaningful when paired with code that reads/writes specific registers.
- Naming is systematic: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, enabling common patterns like mask-and-shift extraction or field composition in driver code.

Risks:
- This is almost certainly generated data. Manual edits are high-risk because consistency across `MASK`/`SHIFT` pairs and adjacent register families matters more than local readability.
- The chunk starts mid-token (`_DC_GPIO_GENLK_CLK_PD_DIS_MASK`), so this view is incomplete; do not assume the first visible define is valid in isolation.
- There is visible redundancy such as repeated `GRPH_CONTROL__GRPH_ARRAY_MODE_*` definitions, which suggests generation artifacts and reinforces that changes should be made from source specs, not by hand.
- A bad mask/shift constant would silently program the wrong hardware bits, causing failures that are hard to diagnose at compile time.

Study notes:
- Read this as hardware schema, not as handwritten C. The value is in grouping related registers and understanding field semantics.
- Start by tracing one subsystem end-to-end, for example HPD (`DC_GPIO_HPD_*` -> `DC_HPDx_*` -> `DISP_INTERRUPT_STATUS*`) or DDC/I2C (`DC_GPIO_I2CPAD_*` -> `DC_I2C_*` -> `DC_I2C_DDCx_*`).
- For display-pipe work, the most relevant visible clusters are `GRPH_*`, `FMT_*`, `DCP_*`, `DIG_*`, `DP_*`, and `HDMI_*`.
- For power-management work, focus on `DCI_*`, `DCO_*`, `DMIF_*`, `DPG_*`, `DENTIST_*`, and `DMCU_*` watermark / sleep / reset fields.

### Chunk 3: `chunk-285d1cf94098-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`

- Purpose: this chunk is a macro-only bitfield map for DCE 6.0 display/register programming. It defines `*_MASK` and `*__SHIFT` pairs used to pack, extract, and test fields inside MMIO register values. This slice covers a large late-file span and ends with the header `#endif`.

- Important symbols/configuration: visible families cluster by hardware block.
  - HDMI/audio/video packets and status: `HDMI_INFOFRAME_CONTROL*`, `HDMI_STATUS`, `HDMI_VBI_PACKET_CONTROL`.
  - Color pipeline and composition: `INPUT_CSC_*`, `OUTPUT_CSC_*`, `INPUT_GAMMA_CONTROL`, `PRESCALE_*`, `REGAMMA_*`, `KEY_*`, `OUT_ROUND_CONTROL`.
  - Overlay/scaler/viewport/display buffer control: `OVL_*`, `OVLSCL_*`, `SCL_*`, `VIEWPORT_*`, `LB_*`, `DC_LB_*`, `DATA_FORMAT`.
  - Timing/update/interrupt flow: `MASTER_UPDATE_*`, `SCL_UPDATE`, `OVL_UPDATE`, `INT_MASK`, `VLINE_STATUS`, `VBLANK_STATUS`, `PRIORITY_A_CNT`, `PRIORITY_B_CNT`.
  - Output link/PHY/clocking: `LVDS_*`, `LVTMA_*`, `TMDS_*`, `UNIPHY_*`, `PIXCLK*_RESYNC_CNTL`, `PLL_*`, `VGA*_PPLL_*`, `SYMCLK*`.
  - Memory/fetch/cross-GPU transport: `MCIF_*`, `PIPE[0-5]_*`, `XDMA_*`.
  - Legacy VGA path: `SEQ*`, `VGA_*`, `SINK_DESCRIPTION*`, `MASTER_COMM_*`, `SLAVE_COMM_*`.

- Dependencies: no functions or types are defined here; consumers need external register addresses and MMIO read/modify/write code. The naming scheme is the dependency contract: code must pair the correct register value with the matching `MASK`/`SHIFT`.

- Integration role: this header is effectively an ABI-facing hardware description layer for the AMD DRM display engine. Driver code uses these constants to program timing generators, color transforms, scalers, overlays, PHYs, PLLs, legacy VGA, and XDMA/MCIF paths without hardcoding bit positions in logic.

- Risks:
  - Extremely dense macro surface with no type safety; using the wrong mask/shift silently programs the wrong bits.
  - Version coupling is strict: these constants are specific to `dce_6_0`; reusing them on another ASIC generation would be hazardous.
  - Many registers expose update/ack/pending handshakes (`*_UPDATE_*`, `*_ACK`, `*_OCCURRED`, `*_INTERRUPT_*`); incorrect sequencing is a likely runtime bug source.
  - This chunk is partial: the first visible line is truncated (`FOFRAME_CONTROL0...`), so the fragment alone is not standalone-compilable.

- Study notes:
  - Read by subsystem, not linearly: color path, scaler/overlay, link/PHY, memory, VGA.
  - Repeated patterns matter more than individual macros: `MASK`/`SHIFT`, `*_ADDRESS` plus `*_ADDRESS_HIGH`, `*_ENABLE`, `*_RESET`, `*_LOCK`, `*_PENDING`, `*_STATUS`.
  - Pipe/link duplication (`PIPE0..5`, `UNIPHY` A-F, multiple `PIXCLK`/`SYMCLK`) shows the file is encoding replicated hardware instances rather than unique logic.
  - The tail section with `DATA_FORMAT`, `DC_LB_MEMORY_SPLIT`, `SCL_TAP_CONTROL`, `INT_MASK`, `VLINE_STATUS`, and `VBLANK_STATUS` looks like shared display-pipeline control fields that higher-level code would likely touch frequently.
