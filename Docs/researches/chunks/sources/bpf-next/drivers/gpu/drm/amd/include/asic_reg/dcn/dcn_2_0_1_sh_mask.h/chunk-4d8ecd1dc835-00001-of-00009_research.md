## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`

Partial view of a generated-style register bitfield header for AMD DCN 2.0.1 display hardware. It defines `__SHIFT` and `__MASK` macros for MMIO register fields, letting driver code pack/unpack values for specific silicon blocks without hardcoding bit positions.

- Purpose:
  - Provides field metadata for display controller registers, not behavior.
  - Encodes per-register bit layout for multiple DCN subsystems: DCCG/clocking, DP DTOs, Azalia/HDA audio, DCHUBBUB arbitration and timeout logic, HUBP/HUBPREQ/HUBPRET plane fetch path, and cursor blocks.
  - Naming convention is systematic: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is typical input to `REG_SET`/`REG_GET`-style helpers elsewhere in AMDGPU.

- Important symbols/configuration visible in this chunk:
  - DCCG / clock tree:
    - `PHYPLLA_PIXCLK_RESYNC_CNTL`, `PHYPLLB_PIXCLK_RESYNC_CNTL`, `DPREFCLK_CNTL`, `DCCG_DS_CNTL`, `DENTIST_DISPCLK_CNTL`, `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2`.
    - These cover pixel clock source selection, DTO enablement, clock gating disables, deep color control, and dynamic frequency switching.
  - Display timing / DTO:
    - `OTG0_PIXEL_RATE_CNTL`, `OTG1_PIXEL_RATE_CNTL`, `DP_DTO0_PHASE`, `DP_DTO1_PHASE`, `DPPCLK*_DTO_PARAM`, `DPPCLK_DTO_CTRL`.
    - These are central to programming pixel-rate conversion and pipe/display clock ratios.
  - Audio / HDA / Azalia:
    - `DCCG_AUDIO_DTO_*`, `AZALIA_AUDIO_DTO`, `AZALIA_*_DMA_CONTROL`, endpoint/root codec register fields.
    - This shows display audio is configured through both DCCG DTO routing and Azalia controller/codec-facing registers.
  - DCHUBBUB / memory arbitration:
    - `DCHUBBUB_ARB_*`, `DCHUBBUB_TIMEOUT_*`, `DCHUBBUB_SDPIF_*`, `DCHUBBUB_RET_PATH_*`.
    - These expose urgency watermarks, DRAM state policy, timeout detection, security levels, and return-path compression control.
  - Plane fetch / HUBP / HUBPREQ / HUBPRET:
    - `HUBP[0-2]_DCSURF_*`, `HUBPREQ[0-1]_DCSURF_*`, `HUBPREQ[0-1]_DCN_*`, `HUBPRET[0-1]_*`.
    - These cover tiling, address programming, viewport geometry, chunk/meta request sizing, flip control, TTU QoS, and read-line interrupts.
  - Cursor:
    - `CURSOR0_[0-1]_*` fields control enablement, format/mode, surface addresses, stereo offsets, QoS, and DMDATA sideband payloads.
  - Security/compression-related bits:
    - Several `TMZ`, `SEC_LVL`, `DCC_EN`, and meta-surface flags indicate trusted-memory and compression state are encoded at register level.

- Dependencies:
  - Depends on companion register-address headers; this file only gives field layout, not register offsets.
  - Intended for use with AMD display register access helpers and ASIC-specific programming sequences in the DRM AMD display stack.
  - Uses plain C preprocessor macros only; no structs, enums, or inline functions are defined here.

- Integration role:
  - This header is a hardware contract layer between DCN 2.0.1 programming code and silicon.
  - Repetition across instances (`HUBP0/1/2`, `HUBPREQ0/1`, `CURSOR0_0/0_1`, `OTG0/1`) suggests higher-level code selects block instance and then applies these masks when constructing register writes.
  - Presence of both display-pipe and audio blocks indicates this header supports broad display-engine bring-up, not a single feature.

- Risks:
  - No type safety or range checking: incorrect shifts/masks silently misprogram hardware.
  - Silicon-version coupling is strict; using `dcn_2_0_1` masks with another revision risks subtle failures.
  - Large duplicated macro surface increases maintenance burden and makes manual review difficult.
  - The chunk is truncated mid-definition (`HUBP2_DCHUBP_REQ_SIZE_CONFIG_C__META_CHUNK_SIZE_C_MASK`), so this is not a complete view of the file.

- Study notes:
  - Read this as a map of hardware domains rather than line-by-line constants.
  - Start from naming prefixes:
    - `DCCG` = clock generation
    - `DCHUBBUB` = hub/arbitration/memory policy
    - `HUBP/HUBPREQ/HUBPRET` = plane fetch/request/return path
    - `CURSOR` = hardware cursor
    - `AZALIA` = HDA audio
  - For practical tracing, pair each macro family with the driver code that writes the corresponding register; this file alone cannot show valid values or programming order.
