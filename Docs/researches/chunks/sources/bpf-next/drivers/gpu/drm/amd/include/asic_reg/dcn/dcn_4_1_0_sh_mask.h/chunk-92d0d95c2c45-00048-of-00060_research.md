## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mainly for `DPCSSYS_CR2_RAWLANE1`, `RAWLANE2`, and `RAWLANE3` digital PHY/PCS/PMA/FSM/IRQ control registers. The file is not executable logic; it is ABI-adjacent hardware interface data used by driver code to read, write, and compose memory-mapped register fields correctly.

Important symbols follow a strict naming convention:  
`<REGISTER>__<FIELD>__SHIFT` gives the starting bit, and `<REGISTER>__<FIELD>_MASK` gives the field mask. Most fields are 16-bit register layouts using `0x....L` masks. Common single-bit fields use shift `0x0` and mask `0x0001L`; multi-bit fields include rate, width, pstate, EQ settings, VCO/ref load values, FSM jump addresses, interrupt masks, and override values.

Visible register groups include:

- `DIG_FSM_*`: FSM override/control, status monitors, fast calibration flags, TX DCC status, common calibration status, IQ phase offset, and CR lock bits.
- `DIG_IRQ_CTL_*`: RX/TX interrupt status, clear bits, and mask registers for reset, request, rate, pstate, adapt request/disable, lane mode, PH2 calibration, loopback, and DCC on-demand IRQs.
- `DIG_PMA_XF_*`: PMA-side lane/MPLL/supervisor overrides, TX/RX override outputs, RTUNE handshakes, MPHY controls, PWM/async controls, and RX adaptation phase map overrides.
- `DIG_PCS_XF_*`: PCS-side TX/RX override inputs/outputs, PCS input/output status, RX adaptation ACK/FOM, TX pre/main/post direction fields, lane number, reserved registers, ATE overrides, EQ overrides, term control, and PH2 calibration controls.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*`: TX/RX FSM enable/status timing controls, clock controls, OCLA controls, loss-of-signal masking, data enable override timing, and continuous calibration/adaptation status.

Dependencies are implicit preprocessor consumers elsewhere in the AMDGPU/DCN driver stack. This header depends only on the C preprocessor, but its constants must match companion register-offset headers and the hardware spec. Driver helpers likely combine these masks/shifts with register access macros to set fields without hardcoding bit positions.

Integration role: this file is part of the ASIC register description layer. It isolates hardware bit layout from display driver code, enabling shared macros to program lane state, link training, PHY calibration, test overrides, and interrupt control for DCN 4.1.0 display hardware.

Risks are mostly data correctness risks. A wrong mask or shift can silently program the wrong hardware bit, corrupt adjacent reserved fields, break link bring-up/training, mis-handle interrupts, or leave override/test paths enabled. Reserved masks are defined explicitly; callers must avoid writing arbitrary values into reserved bits unless the register access pattern preserves them. The repeated lane blocks are highly copy-paste/generated, so lane-specific drift is possible and should be checked against the source register database rather than manually edited.

Study notes: treat this as a hardware contract, not normal application code. Compare lane 1/2/3 blocks structurally: many fields repeat exactly across lanes, which helps spot anomalies. Pay special attention to fields ending in `_OVRD_EN`, `_IRQ_CLR`, `_IRQ_MSK`, and calibration/status bits, because these usually control side effects. The provided chunk starts and ends mid-file, so include guards, includes, offset definitions, and later lane definitions are not visible here.
