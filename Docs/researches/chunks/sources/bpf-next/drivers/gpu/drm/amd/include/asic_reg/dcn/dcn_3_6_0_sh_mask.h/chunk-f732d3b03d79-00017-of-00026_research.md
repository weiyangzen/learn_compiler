## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h` (chunk)

Partial register-definition header for DCN 3.6.0 display hardware. This chunk is entirely `#define` bitfield metadata: `__SHIFT` and `__MASK` constants for several replicated hardware blocks. There is no executable logic here; its value is ABI-like stability for MMIO programming.

**Purpose**
- Encodes field positions/masks for low-level register programming.
- Covers multiple display pipeline instances via repeated namespaces: `AFMT1`-`AFMT4`, `DME0`-`DME4`, `VPG0`-`VPG4`, and `DP_AUX0`-`DP_AUX2`.
- `addressBlock:` comments show hardware block grouping and instance boundaries.

**Important symbol families**
- `AFMTx_*`: audio formatter / HDMI-DP audio packet fields.
  - Audio transport/config: `AFMT*_AFMT_AUDIO_PACKET_CONTROL`, `...CONTROL2`, `...STATUS`, `...AUDIO_SRC_CONTROL`.
  - IEC 60958 channel-status packing: `AFMT*_AFMT_60958_0/1/2`.
  - Audio infoframes: `AFMT*_AFMT_AUDIO_INFO0/1`, `...INFOFRAME_CONTROL0`.
  - Test/diagnostic support: `...AUDIO_CRC_CONTROL`, `...AUDIO_CRC_RESULT`, `...RAMP_CONTROL0-3`.
  - Power gating: `...MEM_PWR`.
- `DMEx_*`: display metadata engine control.
  - Main knobs: `DME*_DME_CONTROL` with `METADATA_ENGINE_EN`, stream type, double-buffer state, missed-transmission status/clear bits.
  - Memory power control: `DME*_DME_MEMORY_CONTROL`.
- `VPGx_*`: video packet generator / generic secondary packet handling.
  - Generic packet byte access: `...GENERIC_PACKET_ACCESS_CTRL`, `...GENERIC_PACKET_DATA`.
  - Per-packet frame/immediate update staging: `...GSP_FRAME_UPDATE_CTRL`, `...GSP_IMMEDIATE_UPDATE_CTRL`.
  - Conflict/lock reporting: `...GENERIC_STATUS`.
  - ISRC/MPEG infoframe payload access: `...ISRC1_2_*`, `...MPEG_INFO0/1`.
  - Memory power state: `...MEM_PWR`.
- `DP_AUXx_*`: DisplayPort AUX channel controller.
  - Core control/arbitration: `...AUX_CONTROL`, `...AUX_SW_CONTROL`, `...AUX_ARB_CONTROL`.
  - Interrupt/status paths for software and link-service requests: `...AUX_INTERRUPT_CONTROL`, `...AUX_SW_STATUS`, `...AUX_LS_STATUS`.
  - FIFO/data window access: `...AUX_SW_DATA`, `...AUX_LS_DATA`.
  - PHY timing/tuning: `...AUX_DPHY_TX_REF_CONTROL`, `...AUX_DPHY_TX_CONTROL`, `...AUX_DPHY_RX_CONTROL0/1`, `...TX_STATUS`, `...RX_STATUS`.
  - GTC sync support over AUX: `...AUX_GTC_SYNC_CONTROL`, `...ERROR_CONTROL`, `...CONTROLLER_STATUS`, `...STATUS`.
  - PHY wake handshake: `...AUX_PHY_WAKE_CNTL`.

**Dependencies and integration role**
- This file is a companion to register-address headers and MMIO access code; on its own it only names bitfields.
- Driver code will combine these `SHIFT`/`MASK` defines with read/modify/write helpers to program per-pipe display blocks.
- Repeated instance numbering implies shared programming model across DIG/AFMT/DME/VPG/AUX instances, likely enabling macro-based or table-driven driver code.

**Risks**
- High copy/paste density: instance-local mistakes are hard to spot because many blocks are mechanically duplicated.
- Bitfield aliasing is present by design in some cases, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share the same shift/mask naming slot; call sites must interpret read/write semantics correctly.
- These constants are effectively hardware ABI. Any mismatch against real silicon docs or register offsets elsewhere will break audio, metadata, infoframes, or AUX transactions silently.
- Chunk ends mid-definition (`DP_AUX2_A...`), so this view is incomplete.

**Study notes**
- Read by block, not linearly: `AFMT` for audio, `DME` for metadata, `VPG` for packet generation, `DP_AUX` for sideband link control.
- The naming convention is consistent: `<REG>__<FIELD>__SHIFT/MASK`. That makes it easy to grep for a register and reconstruct its layout.
- For debugging, the most operationally useful status registers in this chunk are `AFMT*_STATUS`, `DME*_DME_CONTROL` status bits, `VPG*_GENERIC_STATUS`, and `DP_AUX*_AUX_*_STATUS` / `...CONTROLLER_STATUS`.
