## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD DRM ASIC register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for DPCS 4.2.2 `DPCSSYS_CR4_RAWLANE*` registers, mostly 16-bit fields used to read, compose, or update hardware register values.

Important symbol families visible here:

- `DPCSSYS_CR4_RAWLANE0/1/2/3_DIG_*`: per-lane register field definitions. The chunk covers the tail of lane 0, full-looking blocks for lanes 1 and 2, and begins lane 3 before truncation.
- `PCS_XF_*`: PCS transmit/receive interface control and status fields, including `TX_OVRD_IN`, `RX_OVRD_IN`, `TX_PCS_IN`, `RX_PCS_IN`, `*_OVRD_OUT`, `*_PCS_OUT`, loopback enables, rate/width/pstate/lpd controls, `MPLL*` state selection, `RX_VALID`, adaptation ACK/FOM, lane number, termination controls, equalization controls, and phase calibration.
- `ATE_*`: automatic test equipment override fields for RX/TX reset, request, adaptation, data enable, LOS threshold/LFPS, VCO/ref load values, beacon, boost, async, and loopback behavior.
- `FSM_*`: micro/FSM control and diagnostics, including jump address/control, memory address monitor, status bits, fast calibration/adaptation flags, common calibration status, lock bits, DCC flags/status, OCLA enable, and TX EQ update flags.
- `IRQ_CTL_*`: per-lane interrupt status, clear, and mask fields for RX/TX reset/request, rate, pstate, adaptation request/disable, lane transceiver mode, phase-2 calibration, loopback enable, and DCC on-demand IRQ.
- `PMA_XF_*`: PMA override/input/output fields for lane MPLL enable/state, SUP state, TX/RX request/reset/data enable overrides, RTUNE request/ack, MPHY PWM/async/termination controls, and RX adaptation phase map override.
- `TX_CTL_*` / `RX_CTL_*`: lane TX/RX control fields such as FSM enable, clock selection, DCC continuous status, LOS mask count, data-enable override count, adaptation/off-cancel continuous status, and OCLA probe enables.

Dependencies are only implicit in this chunk: there are no includes, functions, structs, or code paths shown. These macros are meant to be consumed by AMD GPU display/link driver code together with matching register address definitions from neighboring generated headers.

Integration role: this file is ABI/binary-tooling-relevant because it encodes exact hardware bit layouts. Driver code can use the `MASK` and `SHIFT` pairs to safely isolate or set MMIO/register fields without C bitfields. The repeated lane-specific prefixes avoid runtime lane indexing inside the macro names and mirror the hardware register map.

Risks and cautions:

- The chunk starts and ends mid-file, so include guards, license text, earlier lane definitions, and the remainder of lane 3 are not visible.
- Reserved fields are explicitly named and masked; writes should preserve reserved bits unless hardware documentation says otherwise.
- Many lane blocks are near-duplicates. Copy/paste or generated-header drift could silently misconfigure one lane if a field differs between lanes.
- All masks here appear limited to 16-bit register fields and use `L` suffix constants; consumers must still use the correct register width/accessor.
- The macro names distinguish similar non-ATE and ATE registers; mixing `PCS_XF_TX_OVRD_IN_1` with `PCS_XF_ATE_TX_OVRD_IN_1` would target different bit layouts.

Study notes: read each comment line as the register name and each following pair as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Most fields are control/status plumbing for DisplayPort/PHY lane bring-up, test overrides, RX adaptation/equalization, clocking, reset/request handshakes, and interrupt handling.
