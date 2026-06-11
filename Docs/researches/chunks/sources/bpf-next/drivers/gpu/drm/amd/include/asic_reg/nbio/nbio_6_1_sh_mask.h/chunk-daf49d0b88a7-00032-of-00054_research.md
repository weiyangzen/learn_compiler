## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield mask/shift header. It defines preprocessor constants for 16-bit PHY digital registers under `DWC_E12MP_PHY_X4_NS_X4_1`, mostly for raw lanes 1, 2, and 3, plus the start of shared `SUPX_DIG_*` supervisor/PLL fields. Each register field appears as paired `__SHIFT` and `_MASK` macros, intended for driver code that constructs, extracts, or updates hardware register values.

Important symbol groups visible here:

- `RAWLANE{1,2,3}_DIG_PCS_XF_*`: PCS/PMA interface controls and status for TX/RX requests, resets, acknowledgements, power state, rate, width, low-power detect, adaptation request/ack, lane number, and TX pre/main/post direction hints.
- `RAWLANE{1,2,3}_DIG_FSM_*`: per-lane FSM control and monitors, including `FSM_OVRD_CTL`, `MEM_ADDR_MON`, `STATUS_MON`, and many one-bit `FAST_*` calibration/adaptation flags.
- `RAWLANE{1,2,3}_DIG_AON_*`: always-on lane calibration/adaptation state, offsets, DFE/AFE tuning values, phase adjust, RTUNE values, adaptation done, slicer control, lane common calibration status, and generic `ADPT_CTL_0..7` full-width values.
- `RAWLANE{1,2,3}_DIG_IRQ_CTL_*`: per-lane RX interrupt indicators, clear registers, and `IRQ_MASK` fields for RX request/rate/pstate/adapt/reset events.
- `RAWLANE{1,2,3}_DIG_PMA_XF_*`: PMA-side override/input/output handshakes for lane MPLL selection, supervisor state, TX/RX request/reset override, ACK status, and lane RTUNE request.
- `RAWLANE{1,2,3}_DIG_TX_CTL_*` and `RX_CTL_*`: lane TX/RX FSM and clock/LOS/data-enable controls.
- `SUPX_DIG_*`: shared PHY supervisor definitions for ID code, refclk override, MPLLA/MPLLB override and ASIC input fields, div-clock settings, RTUNE/resource handshakes, level override, and global ASIC input bits.

The file has no functions or types in this chunk; its dependency surface is the C preprocessor and the AMDGPU register-access conventions used elsewhere. The `L` suffix on masks makes these long integer constants, and most fields are 16-bit masks such as `0xFFFFL`, `0xFFFEL`, or packed field masks like `0x1FE0L`.

Integration role: consumers include this header with address-definition headers and use these macros to avoid hard-coded bit positions when programming NBIO/PHY registers. The repeated lane-specific names encode hardware register identity directly in the macro name, so correctness depends on exact generated names matching the register address map used by the rest of the AMD DRM driver.

Risks and gotchas:

- This is likely machine-generated; manual edits are high risk because a one-bit shift/mask error can misprogram PHY reset, PLL, adaptation, or interrupt behavior.
- Reserved masks are explicitly defined. Callers should preserve reserved bits during read-modify-write unless hardware documentation says otherwise.
- Lane definitions are highly repetitive but not abstracted; copying logic between lane 1/2/3 can silently use the wrong lane macro.
- Many values are hardware handshakes or calibration controls, such as `*_OVRD_EN`, `*_REQ`, `*_ACK`, `*_DONE`, and `FAST_*`; misuse can leave PHY state machines stuck or bypass required calibration.
- The chunk starts mid-definition and ends mid-`SUPX_DIG_ANA_MPLLA_OVRD_OUT`, so include guards, address macros, earlier lanes, and later shared fields are not visible here.

Study notes: read macro names from right to left: register block, register name, field name, then `SHIFT` or `MASK`. For example, `DWC_E12MP_PHY_X4_NS_X4_1_RAWLANE2_DIG_PCS_XF_RX_PCS_IN__ADAPT_REQ_MASK` identifies the `ADAPT_REQ` bit in the raw-lane-2 RX PCS input register. Most single-bit fields use mask `1 << shift`; multi-bit fields show packed widths directly, such as `RATE_MASK 0x0006L` with shift `0x1`, or `MPLLA_MULTIPLIER_MASK 0x1FE0L` with shift `0x5`.
