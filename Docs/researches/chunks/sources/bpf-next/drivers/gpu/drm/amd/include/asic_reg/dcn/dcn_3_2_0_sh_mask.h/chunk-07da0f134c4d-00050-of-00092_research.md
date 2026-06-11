## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU/DCN ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR1_RAWLANEX_DIG_*` and `C20_PHY_CR1_RAWLANEAONX_DIG_*` PHY control/status registers. The visible constants are ABI/binary-tooling relevant because driver code can use them to compose MMIO/register values without hard-coded bit positions.

Important symbol patterns:
- Each register block has `FIELD__SHIFT` and `FIELD_MASK` macros, e.g. `C20_PHY_CR1_RAWLANEX_DIG_RX_IRQ_CTL_IRQ_MASK__RX_REQ_IRQ_MSK__SHIFT` and matching `_MASK`.
- Most fields are 16-bit register layouts, with masks like `0x0001L`, `0x00FFL`, `0xFFFFL`, and reserved masks covering unused bits.
- Visible domains include TX/RX IRQ status/clear/mask/enable, TX/RX PMA/PCS/FW cross-interface override signals, RX equalization/adaptation configuration, FSM override/debug/status controls, firmware scratch registers, calibration skip/fast flags, DCC calibration banks, IQ calibration banks, and per-bank RX adaptation/DFE tap fields.
- Repeated banked layouts appear for bank `0` through `3`, especially DCC, calibration done, IQ calibration, and adaptation state.

Dependencies are purely preprocessor-level: this header provides constants consumed by AMD display/GPU driver source that knows the corresponding register addresses. There are no functions, types, includes, or runtime logic visible in this chunk. The integration role is to keep field extraction/update code synchronized with DCN 3.2.0 C20 PHY register definitions.

Risks:
- Manual edits are high risk: a wrong shift/mask silently writes or reads the wrong hardware bit.
- Many one-bit control fields have adjacent override-enable fields; callers must set value and override-enable bits consistently.
- Reserved masks document unused bits, but callers still need read-modify-write discipline to avoid clobbering reserved state.
- The chunk begins and ends mid-file: the first line is a trailing mask from a previous symbol, and the final symbol is truncated at `RESER`, so this view is incomplete.

Study notes:
- Treat this as generated hardware interface data, not business logic.
- Group related macros by prefix when tracing usage: `RX_IRQ_CTL`, `RX_CTL`, `TX_CTL`, `FSM`, `STARTUP_*`, `CONT_*`, `DCC_*`, and `ADPT_*`.
- For debugging register programming, verify both the `_SHIFT` and `_MASK` macro from the same register/field pair; similarly named fields recur across RAWLANEX and RAWLANEAONX blocks.
