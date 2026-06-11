## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Partial view of a generated AMD DCN 4.1.0 ASIC register field mask/shift header. The visible chunk defines preprocessor constants for 16-bit register fields under `DPCSSYS_CR2_*`, especially `RAWLANE3` and `RAWAONLANE0..3` digital PHY/PMA/PCS control, status, calibration, override, and interrupt-clear fields.

Important symbol pattern: each register-field pair is represented as:

- `...__FIELD__SHIFT` for bit offset.
- `...__FIELD_MASK` for the corresponding bit mask, usually with `L` suffix.
- Reserved fields are explicitly named, e.g. `RESERVED_15_1`, `RESERVED_15_8`, and mask the unused high bits.

Visible functional groups include lane IRQ status/clear bits (`LANE_XCVR_MODE_IRQ_CLR`, `RX_PH2_CAL_REQ_IRQ`, `TX_RESET_IRQ_CLR`), PMA/PCS override controls (`PMA_XF_TX_OVRD_OUT`, `RX_OVRD_OUT_*`, `TXRX_OVRD_IN`), PLL/MPLL controls and status (`MPLLA`, `MPLLB`, `MPLL_DISABLE`, `MASTER_MPLL_LOOP`, `LANE_CMNCAL_MPLL_STATUS`), RX adaptation/calibration fields (`RX_ADPT_*`, `DFE_TAP*`, `RX_DCC_CAL_*`, `FAST_FLAGS`, `FAST_FLAGS_2`), signal detect and LOS controls (`RX_SIGDET_*`, `RX_LOS_MASK_CTL`), and TX DCC bank/config fields.

The file has no functions, types, or runtime logic in this chunk. Its dependency role is compile-time: other AMD DRM/DCN driver code can include this header to compose register values, extract bitfields, and avoid hard-coded bit positions. It likely pairs with address-definition headers, but that is not visible here.

Integration-wise, these macros are ABI/binary-tooling relevant because they encode hardware register layout. A wrong shift or mask changes MMIO programming behavior without compiler diagnostics. Multi-bit fields such as `TX_CLK_SEL_MASK 0x001E`, `RX_PMA_TERM_CTL_R_MASK 0x00C0`, `CTLE_BOOST_ADPT_VAL_MASK 0x03FF`, and full-width `VAL_MASK 0xFFFF` need correct value pre-shifting by callers.

Risks visible in the chunk: it begins mid-token (`fine ...`) and ends mid-definition, so this excerpt alone is not syntactically complete. The repeated lane blocks are highly mechanical; copy-generation errors would be easy to miss. Reserved masks should not be written with arbitrary data unless the surrounding driver intentionally preserves read-modify-write semantics. Many override-enable/value bit pairs must be set coherently, otherwise hardware test/calibration paths may be forced into invalid states.

Study notes: read macro names from right to left: register block, register name, then field. Lane prefixes distinguish normal `RAWLANE3` from always-on `RAWAONLANE0..3` blocks. Most visible AON lane definitions are repeated per lane with identical bit layouts, making them good candidates for table-driven driver code outside this header, but this header itself deliberately stays flat preprocessor data.
