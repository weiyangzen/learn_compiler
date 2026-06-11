## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines C preprocessor constants for bit shifts and masks for `C20_PHY_CR0_LANE0_DIG_*` registers, mainly lane 0 digital PHY transmit/receive control, override, power, calibration, statistics, and analog-interface fields. The visible content contains no functions or types, only `#define` symbols.

Important symbol families:

- `ASIC_TX_OVRD_*`, `TX_ASIC_*`: TX override inputs/outputs and actual ASIC-facing TX fields such as reset, clock ready, data enable, request, low-power detect, pstate, rate, width, MPLL select, TX cursor/equalization, DCC, FIFO, and LBERT pattern controls.
- `TX_PWRCTL_*`: TX power-state programming for `P0`, `P0S`, `P1`, `P2`, power-up timing registers, TX control/status, and DCC calibration/status.
- `ANA_XF_TX_*`: digital-to-analog TX interface override/status/control fields for clocks, resets, data enable, VCM hold, VREG, VBOOST, DCC, termination code, equalization, analog CREG registers, and analog test bus controls.
- `ASIC_RX_OVRD_*`, `RX_ASIC_*`: RX override and ASIC-facing inputs/outputs for reset, invert, data enable, pstate, rate, width, CDR, VCO load/config, signal detect thresholds, DFE/CTLE/VGA/AFE equalization, and RX misc fields.
- `RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`: RX power-state sequencing, RX power-up timing, VCO calibration control/status, CDR/DPLL configuration, SSC gain/counter fields, and frequency bounds.
- `RX_ADPTCTL_*`: RX adaptation state-machine configuration, reset controls, CTLE/VGA/ATT/DFE thresholds, adaptation status registers, slicer/DCC offsets, SSM configuration/final code, and fast flags.
- `RX_STAT_*`, `TX_STAT_*`: sample counters, statistic counters, match controls, load values, stop bits, masks, and comparator clock controls.

Dependencies are implicit C preprocessor use by AMDGPU/DCN driver code. These constants are intended to pair with register address definitions and helper macros elsewhere that read, mask, shift, and write MMIO fields. The chunk itself has no includes and no direct dependency declarations.

Integration role: this file is ABI/binary-tooling relevant because each mask/shift encodes the hardware register layout. Driver code can construct register values by applying `*_MASK` and `*_SHIFT`; tooling can also decode dumps by matching the same symbolic fields. Most registers appear 16-bit wide from masks such as `0xFFFFL`, with reserved regions explicitly represented.

Risks:

- The chunk begins mid-token with `efine`, so this is a partial file view and the first visible line is not syntactically complete in isolation.
- Any wrong shift/mask silently corrupts hardware programming. Examples with multi-bit masks include pstate, rate, width, VCO load, DFE taps, CTLE/VGA controls, and timing counters.
- Reserved masks are defined but should not be treated as writable feature bits by consumers.
- Some field names appear potentially inconsistent in visible text, e.g. `C20_PHY_CR0_LANE0_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN_*` inside a `P2` register family. That may be generated naming, but it is worth verifying before hand-written use.
- Several override registers use paired value and enable fields; setting a value without its corresponding `*_OVRD_EN` bit likely has no effect.

Study notes: read this as a register map, not handwritten logic. Group names encode path: `C20_PHY_CR0` block, `LANE0`, `DIG`, subsystem, register, then field. For each field, the `__SHIFT` gives the starting bit and `MASK` gives the occupied bits before shifting/extraction. The visible chunk heavily covers the lane 0 TX/RX PHY control surface: power sequencing, analog bridge, calibration, adaptation, test/stat counters, and equalization.
