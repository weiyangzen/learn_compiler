## Partial file: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated register-field header for AMD DCN 3.2.0 PHY blocks. It defines `__SHIFT` and `__MASK` macros for bitfields in `C20_PHY_CR0_RAWLANE3_*` and `C20_PHY_CR0_RAWLANEAON0_*` registers, so driver code can pack, unpack, and override hardware control words without hardcoding bit positions.

Important symbol groups visible here:
- `...RAWLANE3_DIG_TX_PCS_XF_*`, `...DIG_TX_FW_XF_*`, `...DIG_TX_IRQ_CTL_*`, `...DIG_TX_CTL_*`, `...DIG_TX_PMA_XF_*`: TX-side PCS/FW handshake, IRQ, control/FSM, PMA override, retune, term/DCC-related fields.
- `...RAWLANE3_DIG_RX_PCS_XF_*`, `...DIG_RX_FW_XF_*`, `...DIG_RX_IRQ_CTL_*`, `...DIG_RX_CTL_*`, `...DIG_RX_PMA_XF_*`: RX-side power state, adaptation, margining, CDR/DCC/equalization, IRQ, PMA handshake, and control/status fields.
- `...RAWLANE3_DIG_FSM_*`: firmware/state-machine override, breakpoints, scratch registers, lock bits, fast-path flags, and many `SKIP_*` calibration controls.
- `...RAWLANEAON0_*`: always-on lane state and calibration storage, especially banked TX/RX DCC, MPLL, IQ, VDAC, CTLE/VGA/AFE offset, and startup/continuous algorithm control fields.

Dependencies and integration role:
- This header is data-only and depends on consumer code elsewhere to apply these macros when reading/writing MMIO registers.
- Naming strongly encodes the hardware block hierarchy: lane (`RAWLANE3`), sub-block (`DIG_TX`, `DIG_RX`, `DIG_FSM`), register, then field.
- The banked `BANK_0..3` and paired `SHIFT`/`MASK` definitions suggest tight coupling to per-rate/per-bank calibration flows and firmware-assisted bring-up logic.

Risks visible in this chunk:
- It is mechanically repetitive; copy/paste or generation errors would be hard to spot manually and would silently misprogram hardware.
- Many `RESERVED_*` fields are exposed only as masks/shifts; callers must avoid writing nonzero reserved bits unless surrounding code explicitly preserves them.
- Similar names differ only by suffixes like `OVRD_EN`, `CLR`, `ACK`, `BANK_n`, `FULL/HALF`, `DATA/BYP/PHASE`; misuse is easy during register programming.
- This file is effectively ABI-like for the hardware interface: changing values or names would risk breaking low-level driver register access.

Study notes:
- Treat each register as a field namespace: pair `__SHIFT` and `__MASK` for the same prefix.
- The visible chunk centers on lane-3 TX/RX bring-up, override paths, IRQ signaling, calibration/margining, and FSM debug/skip knobs.
- `RAWLANEAON0` looks like persistent or always-on calibration/state storage, especially for DCC/MPLL/IQ/VDAC banked values.
- Best way to read it is by block family, not linearly: TX PCS/FW, RX PCS/FW, IRQ/control, FSM, then AON calibration banks.
