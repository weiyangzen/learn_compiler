## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU DCN 3.2.0 register bitfield mask/shift header. It defines C preprocessor constants for 16-bit PHY control/status registers, mainly `C20_PHY_CR2_RAWLANE2_*` and `C20_PHY_CR2_RAWLANE3_*` fields. There are no functions, types, control flow, includes, or runtime logic visible here.

Important symbol pattern: each register field has paired macros:

- `...__FIELD__SHIFT`: bit offset.
- `...__FIELD_MASK`: bit mask, usually with `L` suffix.
- `RESERVED_*` fields document unused bit ranges and their masks.

The visible lane 2 portion covers RX-side firmware, IRQ, control, PMA transfer, and FSM controls. Key groups include `DIG_RX_FW_XF_*`, `DIG_RX_IRQ_CTL_*`, `DIG_RX_CTL_*`, `DIG_RX_PMA_XF_*`, and `DIG_FSM_*`. These expose fields for reset/request/ack handshakes, RX adaptation, margining, CDR status, PPM drift, phase adjustment, IQ codes, interrupt masks/enables/status/clear bits, FSM jump/breakpoint/status/scratch registers, lock bits, and many calibration skip/fast-path flags.

The visible lane 3 portion expands to both TX and RX paths. TX groups include `DIG_TX_PCS_XF_*`, `DIG_TX_FW_XF_*`, `DIG_TX_IRQ_CTL_*`, `DIG_TX_CTL_*`, and `DIG_TX_PMA_XF_*`, with fields for lane loopback, link number, pstate, low-power detect, data enable, inversion, clock readiness, MPLL selection/state, deskew, recalibration, context config, rate/width, VREG/VBOOST/IBOOST, DCC/termination control, RTUNE, and TX IRQ handling. RX lane 3 mirrors lane 2 RX definitions and adds PCS context configuration fields for equalization, CTLE, DFE, CDR VCO, rates, widths, signal detect thresholds, adaptation, off-cancellation, and unique IDs.

Dependencies are implicit: consumers must combine these masks/shifts with register address definitions from companion AMD asic register headers and AMDGPU register access helpers/macros. This file supplies only bit layout metadata; it does not define register addresses or access methods in this chunk.

Integration role: this header is ABI/binary-tooling-relevant because these constants encode the hardware register layout expected by the AMD display driver. Call sites likely use the masks and shifts to compose MMIO/indirect register writes and decode status reads for DCN 3.2 PHY lane bring-up, calibration, IRQ service, firmware handshakes, and diagnostics.

Risks: the macros are highly repetitive and hardware-specific, so a single incorrect mask/shift can silently program the wrong bit. Many similarly named lane 2 and lane 3 symbols differ only by lane number, making copy/paste mistakes plausible. Reserved masks should generally not be written as active values unless the surrounding register helper preserves existing reserved bits. Fields like calibration skip, FSM override, breakpoint, CR lock, reset, and IRQ clear bits can alter hardware sequencing if used incorrectly.

Study notes: read symbols by splitting the name into lane, block, register, and field: `C20_PHY_CR2_RAWLANE3_DIG_RX_PCS_XF_CNTX_CFG_7__TERM_CTRL_MASK` means lane 3, RX PCS transfer context config register 7, `TERM_CTRL` bitfield. Most registers are 16-bit wide. Status/clear pairs follow the visible convention `..._IRQ` and `..._IRQ_CLR`; override pairs usually include both value and enable fields, such as `*_OVRD_VAL` plus `*_OVRD_EN`.
