## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU DPCS register bitfield header. It defines `#define` constants for register field shifts and masks, mainly for DPCSSYS common logic and RAWLANE0/RAWLANE1 PHY/PCS/FSM/IRQ control registers. The visible fields are 16-bit register layouts, with masks using `L` suffix constants such as `0x00008000L`.

Important symbol pattern:

- `DPCSSYS_CR2_*__FIELD__SHIFT`: bit offset for a field.
- `DPCSSYS_CR2_*__FIELD_MASK`: mask for the same field.
- Register grouping is indicated by comments like `//DPCSSYS_CR2_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`.

Major visible register areas:

- Common DPCS control: MPLL init calibration override, RTUNE override, HDMI mode override, PWM clock select/enable, MPLL state control, SRAM init, analog override, firmware/raw ID codes.
- AON/common calibration and power management: RTUNE RX/TX values for indices `0..7`, SRAM boot/load config, power-gate override inputs/outputs, SUP override, VREF stats, reset handshake, reference range override, MPLL power-down timing.
- Per-lane PCS/PMA controls for `RAWLANE0` and `RAWLANE1`: TX/RX override inputs, PCS inputs/outputs, loopback controls, data enable overrides, terminal control, MPHY PWM/async controls, lane MPLL selection/state, RX adaptation settings.
- Per-lane FSM controls: jump/override/break controls, memory address monitor, status monitor, fast calibration/adaptation flags, calibration status bits, CR register/memory locks, DCC flags/status, OCLA controls.
- IRQ controls: RX/TX reset/request/rate/pstate/adaptation interrupts, clear registers, mask registers, lane mode IRQs, PH2 calibration IRQs, loopback IRQs, DCC on-demand IRQ.

Dependencies are implicit preprocessor use only. This header does not define functions, structs, includes, or types in the visible chunk. It is intended to be consumed by AMDGPU display/PHY code that reads or writes MMIO registers using these masks and shifts.

Integration role: this file provides ABI-like hardware register layout constants. Driver code can compose field values by shifting values with `__SHIFT` and masking with `MASK`, or extract fields from hardware register reads. The repeated `RAWLANE0` and `RAWLANE1` blocks indicate lane-specific duplicated register maps with nearly identical field layouts.

Risks:

- These constants must exactly match the ASIC register specification; a wrong bit mask or shift can corrupt hardware sequencing, calibration, power state, IRQ masking, or link training.
- Many fields are override enables/values. Accidentally setting an override enable without the intended value could force TX/RX, MPLL, reset, clock, or power-gate behavior.
- Reserved masks are present but should not be written arbitrarily unless surrounding code preserves reserved bits.
- The file is likely generated; manual edits risk divergence from hardware source data and duplicate-lane consistency.

Study notes:

- Treat each comment header as a register name and each following pair as its field map.
- For multi-bit fields, validate width from mask and shift, e.g. `RATE`, `WIDTH`, `PSTATE`, `VCO_LD_VAL`, EQ gain/tap fields.
- Compare `RAWLANE0` and `RAWLANE1` patterns carefully when studying lane logic; most blocks mirror each other.
- Pay special attention to fields ending in `_OVRD_EN`, `_OVRD_VAL`, `_IRQ_CLR`, and `_MSK`, as these usually control side effects rather than passive status.
