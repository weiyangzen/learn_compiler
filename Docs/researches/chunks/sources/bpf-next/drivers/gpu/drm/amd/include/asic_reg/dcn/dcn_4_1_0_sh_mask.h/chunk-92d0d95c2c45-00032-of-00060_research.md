## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU DCN 4.1.0 register bitfield mask header. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` definitions for DPCSSYS CR0 digital PHY/PCS/PMA/FSM/IRQ fields, mostly 16-bit register fields using `L`-suffixed hex masks.

Important visible register groups:

- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*`: lane 3 PCS interface fields for RX override/input/output, adaptation, EQ, lane number, ATE overrides, term control, PH2 calibration, TX/RX loopback/data enable overrides.
- `DPCSSYS_CR0_RAWLANE3_DIG_FSM_*`: lane 3 FSM control/status and fast calibration flags, including jump/override controls, memory address monitor, status bits, fast RX/TX calibration toggles, common calibration status, lock bits, DCC flags/status, OCLA enables, and IQ phase offset.
- `DPCSSYS_CR0_RAWLANE3_DIG_IRQ_CTL_*`: interrupt status, clear, and mask fields for RX/TX reset/request/rate/pstate/adapt events, lane transceiver mode, PH2 calibration, loopback, and DCC on-demand interrupts.
- `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_*`: PMA interface override/status fields for MPLL lane enables, supervisor state, TX/RX request/reset/data/async/loopback controls, RTUNE request/ack, MPHY PWM/termination controls, and RX adaptation phase map override.
- `DPCSSYS_CR0_RAWLANE3_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX control FSM, clock, DCC continuous status, OCLA, LOS mask, data enable override timing, off-cancellation/adaptation continuous status.
- `DPCSSYS_CR0_RAWAONLANE{0,1,2}_DIG_*`: repeated always-on lane register fields for calibration/adaptation telemetry and controls: AFE/CTLE/DFE offsets, IQ/phase adjust, MPLL coarse tune/disable/status, RX adaptation values, fast flags, slicer controls, signal detect controls, DCC calibration codes, firmware config words, lane transceiver mode, and TX/RX DCC bypass controls.

Dependencies are implicit: consumers need matching register address definitions elsewhere, plus AMDGPU register access helpers/macros that combine `SHIFT` and `MASK` for read-modify-write operations. This header itself declares no functions, types, includes, or runtime logic.

Integration role: this file is ABI/binary-tooling relevant because these constants encode the exact hardware register layout expected by the AMD display driver for DCN 4.1.0 ASICs. The paired naming convention lets driver code set/extract fields without hardcoding bit positions.

Risks and gotchas:

- The chunk starts mid-definition context, so earlier header guards/includes and preceding register fields are not visible.
- Many fields are reserved; driver code should avoid writing nonzero reserved bits unless hardware documentation requires it.
- Similar repeated blocks across lanes make copy/paste mistakes easy, especially lane suffixes `RAWLANE3` vs `RAWAONLANE0/1/2`.
- Masks imply mostly 16-bit registers; using wider writes without preserving unrelated bits could corrupt adjacent/reserved fields.
- Some fields are override-enable pairs, where setting a value field without the corresponding `*_OVRD_EN` bit likely has no effect.

Study notes: read these macros as a hardware map, not as algorithmic code. For any field, the usable value width is determined by the mask after shifting; e.g. `*_RATE_MASK 0x0006L` with shift `0x1` is a 2-bit field. The visible lane blocks show the same register schema repeated per physical lane, which is useful for comparing generated register definitions or validating decoder tooling.
