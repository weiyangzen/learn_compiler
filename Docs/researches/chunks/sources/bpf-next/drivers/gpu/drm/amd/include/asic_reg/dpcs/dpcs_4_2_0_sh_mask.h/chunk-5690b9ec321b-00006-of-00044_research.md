## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a hardware register bitfield header for AMD DPCS 4.2.0 display/PHY blocks. It defines `#define` constants for register field shifts and masks, mostly 16-bit fields encoded as `*_SHIFT` and `*_MASK`. There is no executable logic in this view; its purpose is to let driver code construct, extract, and update MMIO/register values safely by symbolic field name.

Important symbol families visible here:

- `DPCSSYS_CR0_LANE3_*`: lane 3 digital/analog TX/RX override, status, power-control, DCC DAC, clock-align, LBERT, RX statistic, analog TX, and measurement fields.
- `DPCSSYS_CR0_RAWCMN_*`: common raw PHY controls for reset, MPLLA/MPLLB override, SSC, common power gating, SRAM boot/load, RTUNE values, VREF status, resource handshake, and firmware/PCS ID codes.
- `DPCSSYS_CR0_RAWLANE0_*`: raw lane 0 PCS/PMA/FSM/IRQ/TX/RX controls, including TX/RX override inputs/outputs, PCS/PMA handshakes, adaptation controls, equalization overrides, fast calibration flags, interrupt status/clear/masks, and lane/PMA crossbar controls.
- Common fields include `REQ`, `ACK`, `RESET`, `PSTATE`, `RATE`, `WIDTH`, `LPD`, `MPLLA/B`, `OVRD_EN`, `*_OVRD_VAL`, `*_OVRD_EN`, `RESERVED_*`, and calibration/statistical counters.

Dependencies are implicit C preprocessor usage only. The constants are intended to be consumed by AMD DRM register access helpers elsewhere, likely alongside address headers for the same ASIC block. The naming convention couples each field to a hardware register name, so users need the matching register address definitions and normal read/modify/write macros from the AMDGPU/DC codebase.

Integration role: this header is part of the ABI between the driver source and AMD display PHY hardware. Driver code can use these masks/shifts to program PHY lane state, override link training behavior, set TX power states, inspect RX adaptation/stat counters, control PLL/SSC settings, manage power gating, and handle raw lane interrupts without hard-coding bit numbers.

Risks and gotchas:

- These definitions are hardware-contract data. A wrong mask or shift can silently program the wrong PHY bit and cause display link failures, bad training, clocking issues, or unstable power transitions.
- Many fields are paired value/enable bits, for example `*_OVRD_VAL` with `*_OVRD_EN`. Setting a value without its enable bit may have no effect; setting enable without the intended value may force stale or unintended state.
- Several masks target reserved bits. Code should generally preserve reserved bits during read/modify/write unless hardware documentation explicitly says otherwise.
- Field widths vary and are not always obvious from names: e.g. `RATE` may be 2 or 3 bits depending on register family, `PSTATE` is often 2 bits, counters may span 13-15 bits, and some values are split across multiple registers.
- The chunk starts and ends mid-file, so include guards, register address definitions, generated provenance, and later fields are not visible here.

Study notes: read this as a register-map slice, not as normal C logic. Group symbols by prefix: `LANE3` is per-lane detailed PHY control, `RAWCMN` is common/shared PHY state, and `RAWLANE0` is raw lane 0 PCS/PMA/FSM/IRQ plumbing. For any driver change, trace from the register address macro to the matching `__FIELD_MASK` and `__FIELD__SHIFT`, then verify whether the field is status, control, override input, override output, or interrupt clear semantics before writing it.
