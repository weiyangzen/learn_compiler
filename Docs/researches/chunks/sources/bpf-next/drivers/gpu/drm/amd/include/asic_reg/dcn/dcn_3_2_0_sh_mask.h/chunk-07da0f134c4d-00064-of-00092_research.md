## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It contains only preprocessor `#define`s for register field shifts and masks, mostly for C20 PHY CR2 lane/PHY control blocks and the start of CR3. There are no functions, structs, enums, or executable logic.

Important symbol families:

- `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_*`: RX control, phase adjustment, IQ margining, RX margin status/error, IRQ enables/acks, PMA override/input handshakes.
- `C20_PHY_CR2_RAWLANEX_DIG_FSM_*`: PHY firmware/FSM controls, jump/breakpoint/status registers, scratch registers, lock bits, fast-mode flags, and many skip-calibration bits for TX/RX startup, continuous, DCC, IQ, AFE, DFE, VGA, CTLE, margining, etc.
- `C20_PHY_CR2_RAWLANEAONX_DIG_TX_*` and `*_RX_*`: always-on TX/RX firmware state, SRAM recovery, calibration banks, DCC codes, PLL A/B calibration done bits, override inputs, signal detect, CDR detector, VDAC/IDAC offsets, adaptation banks, and status bits.
- `C20_PHY_LANE0_PIPE2_*` and `C20_PHY_LANE1_PIPE2_*`: per-lane PIPE2 LPC PHY controls. Lane 0 and lane 1 blocks are near-identical, covering RX margining, elastic buffer, RX EQ/control, TX de-emphasis/presets, HDP TX controls, VDR read/write address/data windows, custom serdes/HDMI rate, width, LFPS, recalibration/deskew override, and TX EQ override fields.
- The chunk ends at the beginning of `c20_phy_cr3_rdpcspipecrind` with `C20_PHY_CR3_SUP_DIG_IDCODE_LO`.

Dependencies and integration role:

- This header is hardware ABI surface: masks and shifts encode exact register layouts expected by AMD display/PHY driver code.
- It is likely consumed by register read/modify/write helpers elsewhere in the AMD DRM tree, paired with separate address-offset headers not visible in this chunk.
- The naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` supports generic field extraction/composition macros.

Risks:

- Values are literal hardware contracts; a wrong mask or shift can silently program reserved bits or misconfigure PHY calibration, signal detect, PLL/DCC, lane training, or margining.
- Many registers are 16-bit-style masks (`0xFFFFL`, `0xFF00L`), while PIPE LPC/VDR fields use 8-bit masks (`0xFFL`); callers must use the correct access width.
- The chunk starts mid-definition (`T 0x8`), so the first visible line is incomplete and should not be treated as meaningful standalone source.
- Repeated lane/bank patterns invite copy-paste mistakes; lane number, bank number, PLL A/B, full/half rate, and TX/RX prefixes are the key differentiators.

Study notes:

- Treat this file as generated register metadata, not handwritten driver logic.
- When tracing behavior, search for the macro basename without `_MASK`/`__SHIFT` to find actual hardware programming sites.
- Preserve reserved masks and field widths exactly during any regeneration or diff review.
- For calibration-related debugging, the dense families to inspect are `*_CAL_DONE*`, `*_DCC_*`, `*_SKIP_*`, `*_FAST_*`, and `*_ADAPT_*`.
