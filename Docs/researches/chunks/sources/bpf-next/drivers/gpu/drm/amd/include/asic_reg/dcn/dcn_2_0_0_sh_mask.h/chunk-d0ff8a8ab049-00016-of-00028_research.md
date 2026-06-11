## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

Partial register-field mask header for AMD DCN 2.0 display hardware. This chunk is purely declarative: it defines `#define` constants for bit `__SHIFT` and `__MASK` values used to pack/unpack MMIO register fields. The chunk starts mid-definition and ends mid-definition, so it is not a complete view of the file.

Purpose:
- Provide per-register field metadata for DP AUX engines (`DP_AUX0` tail, then `DP_AUX1` through `DP_AUX5`) and the start of the `DIG0` digital encoder block.
- Support low-level driver code that reads/writes hardware registers using field masks rather than hard-coded bit arithmetic.

Important symbols/configuration:
- AUX blocks are grouped by `// addressBlock:` comments such as `dce_dc_dio_dp_aux1_dispdec`.
- Each AUX instance exposes the same register families:
  - `DP_AUXn_AUX_CONTROL`: enable/reset, low-speed read mode, HPD selection, deglitch/test/impcal controls.
  - `DP_AUXn_AUX_SW_CONTROL`, `..._SW_STATUS`, `..._SW_DATA`: software-triggered AUX transactions, byte count/indexing, reply/error status.
  - `DP_AUXn_AUX_LS_STATUS`, `..._LS_DATA`: low-speed AUX path state and payload windows.
  - `DP_AUXn_AUX_ARB_CONTROL`: arbitration between software and DMCU ownership of AUX register access.
  - `DP_AUXn_AUX_INTERRUPT_CONTROL`: done/error interrupt, ack, and mask bits.
  - `DP_AUXn_AUX_DPHY_TX_*`, `..._RX_*`: physical-layer timing, thresholds, precharge, timeout, and live TX/RX status.
  - `DP_AUXn_AUX_GTC_SYNC_*`: AUX-based GTC sync enablement, retry/error thresholds, controller state, and transaction status.
  - `DP_AUXn_AUX_PHY_WAKE_CNTL`: AUX PHY wake request/ack handshake.
- `DIG0` starts a different functional area:
  - `DIG0_DIG_FE_CNTL`: source select, bypass, pixel select, Dolby Vision, TMDS format.
  - `DIG0_DIG_OUTPUT_CRC_*`, `DIG0_DIG_TEST_PATTERN`, `DIG0_DIG_FIFO_STATUS`: diagnostics/test/calibration.
  - `DIG0_HDMI_*`: HDMI control/status plus metadata, audio, ACR, VBI, infoframe, generic packet, and double-buffer controls.
  - `DIG0_DME_CONTROL`: metadata engine enable/requestor/double-buffer state.
  - `DIG0_AFMT_*`: audio formatting, ISRC, MPEG info, and generic packet payload/header bytes.

Dependencies and integration role:
- By naming and content, this header is meant to be consumed by companion AMD display-driver register access code and paired with register address/offset definitions elsewhere in the ASIC register tables.
- The repeated AUX instance layout suggests higher-level code can share logic across AUX ports and substitute only the instance-specific register names.
- `DIG0` definitions integrate with HDMI/AFMT packet programming and encoder bring-up paths, while AUX definitions integrate with DisplayPort sideband transactions, HPD handling, and timing sync.

Risks:
- Heavy repetition across `AUX1` to `AUX5` makes regeneration or copy errors hard to spot; one wrong mask would silently corrupt unrelated bits.
- Several fields have alias-like names on the same bit positions, e.g. `...USE_AUX_REG_REQ` and `...PENDING_USE_AUX_REG_REQ`; callers need the correct semantic context, not just the bit value.
- ACK / clear / pending fields (`...ACK`, `...TAKEN_CLR`, interrupt acks) likely have write-sensitive semantics; misuse could lose events.
- Raw `L`-suffixed hex masks provide no type safety and assume correct 32-bit register handling by callers.
- The chunk is partial: the first macro is cut off, and the `DIG0_AFMT_GENERIC_1` block is truncated, so any analysis of surrounding register families is incomplete.

Study notes:
- Read these macros as pairs: `FIELD__SHIFT` gives bit position, `FIELD__MASK` gives covered bits.
- AUX status fields encode both transaction completion and detailed receive-path failures: timeout, overflow, invalid start/stop, sync errors, HPD disconnect, and reply byte count.
- `AUX_GTC_SYNC_*` is a notable sub-feature: it adds lock acquisition, retry, and error-threshold management on top of normal AUX traffic.
- `DIG0` is not AUX-related; it is the digital output/packetization side of the display pipeline, especially HDMI and AFMT payload programming.
- For later study, compare identical AUX blocks across instances first, then focus on where driver code selects instance `n`; that is likely where these macros become operational.
