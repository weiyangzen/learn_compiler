## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register field header. It defines preprocessor constants for bit shifts and masks, mostly for `C20_PHY_CR1_RAWLANE3` and `C20_PHY_CR1_RAWLANEAON0/1` PHY control/status registers. The visible registers are 16-bit-oriented: masks are typically `0x....L`, with explicit `RESERVED_*` masks documenting unused bits.

Important symbol pattern: each register field appears as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Visible groups include RX firmware/clock handshake fields, RX IRQ mask/enable/status/clear bits, RX control/adaptation/margin/CDR fields, PMA override fields, FSM override/status/scratch/lock fields, fast-path and skip-calibration flags, TX/RX calibration banks, DCC codes, IQ/DFE/VGA/CTLE adaptation values, signal-detect controls, and lane/transceiver override controls.

Key visible configuration surfaces:
- `*_IRQ_CTL_*`: masks, enables, status bits, and clear bits for RX request, rate, pstate, adapt, reset, termination, and margining events.
- `*_DIG_RX_CTL_*`: RX termination, adaptation mode, PPM drift, CDR detector status, margining, IQ/phase adjustment, and FSM interrupt controls.
- `*_DIG_FSM_*`: firmware FSM override/jump/breakpoint/status, scratch registers, lock bits, fast-mode flags, and many skip-calibration controls for TX/RX startup/rate/continuous calibration paths.
- `*_RAWLANEAON0/1_DIG_TX_*`: always-on lane TX state, SRAM recovery, startup/continuous algorithm skip flags, fast TX flags, lane mode, HP protection, DCC calibration banks, and TX calibration done bits.
- `*_RAWLANEAON0_DIG_RX_*`: RX startup/adapt/continuous algorithm skip flags, fast RX flags, calibration offsets, DCC/IQ calibration banks, DFE tap/adaptation values, signal-detect filtering, CDR detector controls, and RX PMA/input/output overrides.

Dependencies are not visible in this chunk. As a macro-only header, it likely pairs with a separate address-definition header and common AMDGPU/DC register access helpers that combine register addresses with these shift/mask constants. This file itself provides no functions, types, or runtime logic.

Integration role: this is hardware ABI-adjacent source. Driver code uses these constants to compose read/modify/write values for DCN PHY registers without hard-coding bit positions. Correctness depends on exact correspondence with the ASIC register spec.

Risks: hand-editing is high risk because one-bit errors can alter PHY calibration, interrupt masking, power-up sequencing, or signal-detect behavior. Many symbols are repetitive and banked (`BANK_0..3`, `AON0/1`), so copy/paste drift is easy. Reserved masks indicate callers should preserve or avoid touching undocumented bits during register updates. The chunk begins and ends mid-file, so include guards, generated metadata, address definitions, and later symbols are not visible here.

Study notes: read symbol names by hierarchy: block/lane, submodule, register, field. Most single-bit controls use mask `0x0001L` with shift `0x0`; packed fields use adjacent ranges such as 8-bit low/high halves (`0x00FFL`/`0xFF00L`) or calibration bank selectors. The repeated skip/fast/calibration families are useful landmarks for understanding PHY bring-up and adaptation sequencing in the surrounding AMD display driver.
