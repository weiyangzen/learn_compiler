## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for DWC E12MP PHY x4 NBIO lane/control blocks. The visible content is entirely preprocessor metadata: no functions, structs, includes, or executable logic.

Important symbol patterns:
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE{1,2,3}_...__FIELD__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE{1,2,3}_...__FIELD_MASK`
- `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_...__FIELD__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_...__FIELD_MASK`

The raw lane sections expose 16-bit register layouts for:
- PCS/PMA TX and RX override handshakes: `REQ`, `RESET`, `ACK`, `PSTATE`, `RATE`, `WIDTH`, `LPD`, `OVRD_EN`.
- RX adaptation and equalization: `ADAPT_AFE_EN`, `ADAPT_DFE_EN`, `ADAPT_REQ`, `ADAPT_CONT`, `OFFCAN_CONT`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `ATT/VGA/CTLE/DFE_TAP*`.
- FSM/debug controls: `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, `FSM_OVRD_EN`, `STATE`, `CMD_RDY`, `ALU_OVFLW`.
- IRQ status/clear/mask bits for RX reset, request, rate, pstate, adapt request, and adapt disable events.
- Timing/clock controls: `TX_WAIT_MPLL_OFF_TIME`, `TX_CLK_EN`, `TX_CLK_SEL`, `RX_LOS_MASK_CNT`, `RX_DATA_EN_OVRD_CNT`.

The `SUPX_DIG` section covers shared PHY/supervisor-level controls:
- ID code low/high data registers.
- Reference clock and PHY reset overrides.
- MPLLA/MPLLB enable, divider, multiplier, SSC, bandwidth, coarse tune, calibration, power-control, and status fields.
- RTUNE, termination, VREF, VBOOST, and analog override/status fields.
- ASIC input mirror fields such as `PHY_RESET`, `REF_CLK_EN`, `RTUNE_REQ`, `MPLLA_STATE`, `MPLLB_STATE`, and `BG_EN`.

Dependencies are implicit: this header is meant to be included by AMDGPU DRM code that reads/writes MMIO or indirect PHY registers using mask/shift helpers. The names assume companion address-definition headers exist, but no address macros are visible in this chunk. The `L` suffix on masks indicates long integer constants, typical for register macros.

Integration role: these macros provide ABI-sensitive hardware register layout definitions. Driver code can compose or decode 16-bit field values by masking with `*_MASK` and shifting by `*_SHIFT`. The repeated lane naming suggests lane-specific control paths where the same register schema is replicated for lanes 1, 2, and 3.

Risks:
- Manual edits are high risk because mask/shift mismatches can silently program wrong hardware bits.
- Reserved fields are explicitly named and masked; callers should preserve them during read-modify-write operations.
- The chunk begins and ends mid-file, so visible definitions may be incomplete; the first and last macros are truncated partial context.
- Many fields are single-bit override enables paired with override values. Setting value bits without the matching enable bit likely has no effect, while setting enable bits incorrectly could force PHY state.

Study notes:
- Treat this as hardware-description data, not business logic.
- Follow the naming hierarchy: PHY instance -> lane/supervisor block -> register -> field.
- For each register, the `__SHIFT` and `_MASK` pair documents bit position and width.
- The repeated rawlane 2/3 blocks are useful for comparing register layout consistency across lanes.
