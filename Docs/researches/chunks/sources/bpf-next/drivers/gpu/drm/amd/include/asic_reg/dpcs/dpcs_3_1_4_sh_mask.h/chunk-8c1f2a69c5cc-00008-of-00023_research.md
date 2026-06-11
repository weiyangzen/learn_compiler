## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DPCS 3.1.4 ASIC register bitfield header. It contains only preprocessor constants: `__SHIFT` and `_MASK` macros for 16-bit register fields, mainly under `DPCSSYS_CR1_*`. The file is data/configuration for low-level MMIO register programming, not executable logic.

Important visible symbol families:

- `DPCSSYS_CR1_SUP_DIG_*`: supervisor digital controls for MPLLA/MPLLB, HDMI clock dividers, spread-spectrum clocking, fractional-N PLL fields, charge pump settings, prescalers, bandgap, rtune, analog override/status, and power-control FSM status.
- `DPCSSYS_CR1_SUP_ANA_*`: mostly reserved upper-byte masks for analog supervisor registers.
- `DPCSSYS_CR1_LANE0_*` and `DPCSSYS_CR1_LANE1_*`: per-lane TX/RX override, ASIC input/output, power state, timing, DCC DAC, clock alignment, LBERT, RX statistic/match-counter, analog TX equalization, and status fields.
- Repeated `_OVRD_IN`, `_OVRD_OUT`, `_ASIC_IN`, and `_ASIC_OUT` naming distinguishes software override paths from normal ASIC signal paths.
- Many fields are paired with explicit override-enable bits, for example `*_OVRD_EN`, `*_OVRD_IN_EN`, `*_CLK_EN_OVRD_EN`, `*_RESET_OVRD_EN`.

Dependencies are implicit: consumers must include this header alongside register-address definitions and use these masks/shifts with register read-modify-write helpers. No includes, types, functions, structs, or build directives are visible in this chunk.

Integration role: this header is part of AMD GPU DRM display/PHY register access. It provides ABI-like hardware field layout constants for programming DisplayPort/HDMI physical-layer PLLs, lane power states, TX equalization, RX adaptation, calibration, and test/status paths. Correctness depends on exact bit positions matching the ASIC register specification.

Risks and gotchas:

- The chunk begins mid-definition: the first visible line lacks `#define`, so syntactic validity cannot be assessed from this partial view.
- Reserved masks are present throughout; write paths should preserve reserved bits unless hardware documentation says otherwise.
- Lane and PLL macro blocks are highly repetitive. Copy/paste or generator errors are plausible; changes should be diffed mechanically against the hardware source of truth.
- There is a visible typo-like macro segment: `SHIFT_MASTER_LANE_ORVD_EN` uses `ORVD`, not `OVRD`. Consumers must use the exact generated name unless the header is regenerated/fixed consistently.
- Some similarly named fields differ in width between override and ASIC paths, such as SSC step-size high bits. Verify against the spec before assuming symmetry.
- These macros expose raw hardware control; incorrect masks/shifts can break display link training, PLL lock, power sequencing, or calibration in ways that may be hardware-specific and hard to reproduce.

Study notes: read this as a register map, not as driver policy. Group macros by prefix, then compare `MPLLA` vs `MPLLB` and `LANE0` vs `LANE1` for symmetry. For any consumer code, check whether it uses mask/shift helpers correctly, preserves reserved bits, and pairs override values with the corresponding override-enable fields.
