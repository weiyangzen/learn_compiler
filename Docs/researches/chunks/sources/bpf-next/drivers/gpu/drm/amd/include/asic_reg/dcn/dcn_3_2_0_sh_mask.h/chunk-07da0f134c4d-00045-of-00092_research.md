## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR1_RAWLANE2` and the beginning of `C20_PHY_CR1_RAWLANE3`. The visible content is data-only preprocessor metadata: no functions, types, includes, or executable logic appear in this slice.

Important symbols are grouped by hardware register name comments such as `//C20_PHY_CR1_RAWLANE2_DIG_TX_PCS_XF_OVRD_IN_1`. Each group provides `__FIELD__SHIFT` and `__FIELD_MASK` macros. The macros encode 16-bit register layouts using hex masks with `L` suffixes. Common fields include reset/request handshakes (`RESET`, `REQ`, `ACK`), override-enable pairs (`*_OVRD_EN`), lane/link controls, PLL state controls (`MPLLA`, `MPLLB`, `MPLL_EN`), TX/RX rate and width fields, DCC/term controls, RX adaptation and margining fields, interrupt masks/enables/status/clear bits, and FSM/debug controls.

The visible register areas cover several integration surfaces:
- TX PCS/FW/PMA cross-fabric controls for lane 2, then similarly for lane 3.
- RX PCS/FW/PMA controls for lane 2, then similarly for lane 3.
- IRQ control blocks for TX and RX, including mask, enable, status, and clear registers.
- RX equalization/adaptation/margining configuration and status fields.
- FSM control/status/debug fields including jump override, breakpoints, firmware scratch registers, lock bits, fast-path controls, and many calibration-skip toggles.

Dependencies are implicit: these macros are meant to be consumed by AMDGPU/DCN driver code that reads/writes MMIO or indirect PHY/register spaces, likely alongside corresponding register address definitions from nearby ASIC register headers. The chunk itself depends only on the C preprocessor.

Risks are typical for generated hardware register headers. A wrong shift or mask can silently corrupt adjacent reserved or control bits. Many fields are paired value/override-enable bits, so using only the value mask without enabling the override may have no effect, while enabling an override unintentionally can bypass firmware or hardware state machines. Reserved masks are defined but should generally not be written as data fields unless surrounding driver helpers explicitly preserve them. The lane 2 and lane 3 blocks are highly repetitive, so copy/paste or generator drift could be hard to spot by review.

Study notes: read these macros as ABI between driver code and DCN 3.2.0 hardware, not as business logic. To understand behavior, trace call sites that combine `*_MASK` and `*_SHIFT` with register write helpers. Pay special attention to IRQ clear registers, calibration skip/fast-mode fields, and RX margin/adaptation controls because they affect hardware sequencing and diagnostics. The provided chunk begins mid-register and ends mid-definition, so file-level guards, includes, and the complete lane 3 RX FW section are not visible here.
