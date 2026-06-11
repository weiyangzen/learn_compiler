## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DPCS 3.1.4 hardware register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit fields with `L`-suffixed hexadecimal masks. There are no functions, structs, includes, or executable logic visible here.

Important symbol families visible:

- `DPCSSYS_CR2_LANE2_*`: tail of lane 2 analog TX/RX override, calibration, status, DCC, signal-detect, and reserved/NC field definitions.
- `DPCSSYS_CR2_LANE3_*`: lane 3 ASIC, TX/RX power control, clock alignment, LBERT, RX statistics, analog TX override/status, and reserved analog register field definitions.
- `DPCSSYS_CR2_RAWCMN_*`: raw common PHY controls for functional reset, MPLLA/MPLLB overrides, SSC/FracN fields, PLL state, SRAM boot/load, power gating, supervisor overrides, RTUNE values, firmware ID fields, and common calibration/status fields.
- `DPCSSYS_CR2_RAWLANE0_*`: raw lane 0 PCS/PMA/FSM/IRQ bridge fields, including TX/RX override inputs/outputs, PCS/PMA handshakes, equalization override values, FSM fast-path calibration flags, lock/status monitors, and IRQ status/mask/clear fields.

The core pattern is `REGISTER__FIELD__SHIFT` paired with `REGISTER__FIELD_MASK`. Consumers use these constants to isolate or compose hardware register values. Many registers expose explicit override-enable fields such as `*_OVRD_EN`, `*_OVRD_OUT`, `*_OVRD_VAL`, and self-clear-disable fields, which are especially sensitive because they can force PHY behavior away from automatic sequencing.

Dependencies are implicit rather than textual: this header is useful only alongside code that knows the corresponding register addresses and performs MMIO/register read-modify-write operations. The field names encode the hardware block hierarchy: CR2 lane-local DPCS registers, raw common PLL/supervisor registers, raw lane PCS/PMA interfaces, FSM state/control, and IRQ control.

Integration role: this is part of the AMDGPU DRM low-level ASIC register interface. It acts as a source-level hardware ABI map: driver code can refer to named fields instead of hard-coded bit positions when configuring DisplayPort/PHY lanes, PLLs, calibration, power states, loopback, equalization, interrupts, and diagnostics.

Risks and gotchas:

- Reserved and `NC` fields are heavily present; driver writes should preserve them unless hardware documentation says otherwise.
- Exact spelling matters. Names such as `TRESH` and `ORVD` appear generated and should not be “corrected” casually because consumers may depend on them.
- Override-enable bits can bypass normal PHY/firmware sequencing and may cause hardware bring-up, link training, or power-management failures if set incorrectly.
- Several fields are split across registers, such as `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, or TX EQ leg pull enable/direction ranges.
- The chunk begins and ends mid-file: the first visible line appears truncated before a `#define`, and the last visible symbol `DPCSSYS_CR2_RAWLANE0_DIG_PMA_XF_RX_ADAPT_OVRD_OUT__RESERVED_15_8__` is incomplete in this partial view.

Study notes: read this file by prefix and register block rather than linearly. The repeated `SHIFT`/`MASK` pairs describe bit packing; the comments name each register. Treat these constants as hardware contract data, not ordinary application configuration.
