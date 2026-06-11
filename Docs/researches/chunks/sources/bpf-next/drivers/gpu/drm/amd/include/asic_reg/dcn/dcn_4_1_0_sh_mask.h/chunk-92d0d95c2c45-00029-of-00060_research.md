## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header fragment. It defines `#define` constants for register field shifts and masks, mostly for `DPCSSYS_CR0_LANE1`, `LANE2`, and the start of `LANE3` DisplayPort/PHY control and status registers. The file is data/configuration source rather than executable logic.

Important symbols are consistently named as:

- `REGISTER__FIELD__SHIFT`: bit offset for a hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field, generally 16-bit-wide values with `L` suffix.
- Comment markers like `//DPCSSYS_CR0_LANE2_DIG_ASIC_TX_OVRD_IN_0` group fields by register.

Visible register groups cover lane digital ASIC overrides, ASIC input/output views, TX/RX power control, VCO calibration, CDR/DPLL, adaptation control, statistics/match counters, MPHY/PWM controls, analog TX/RX override outputs, analog status, termination code controls, ATB measurement, DAC/calibration controls, and equalization fields. Lane 2 dominates the chunk; lane 1 ends analog RX definitions, and lane 3 begins with the same digital ASIC override pattern.

There are no C functions, structs, includes, or direct dependencies visible in this chunk. Its practical dependency is naming compatibility with AMDGPU/DC display register-access macros elsewhere in the driver, which typically combine register addresses from companion headers with these shift/mask constants for field extraction and update.

Integration role: this header gives low-level bit layout metadata for DCN hardware programming. Driver code can write or read packed register fields without hardcoding numeric shifts and masks inline. The repeated lane-specific naming implies per-lane PHY programming paths can select the correct lane register constants while sharing higher-level control logic.

Risks and caveats:

- The chunk starts mid-definition (`N_REG__SHIFT 0x0`) and ends mid-symbol (`DPCSSYS_CR0_LANE3_DIG_ASI...`), so file-level guards, includes, generation metadata, and complete lane 3 coverage are not visible.
- These constants must exactly match hardware specs; a one-bit mask or shift error can silently misprogram PHY power, calibration, equalization, loopback, or clock/data recovery behavior.
- Many fields are marked `RESERVED`, `NC`, or similarly nonfunctional; driver code should avoid modifying reserved bits unless hardware documentation explicitly requires preserved/write values.
- Override-enable fields often sit next to override values, for example `*_OVRD_EN`, `*_OVRD_*`, or `*_EN`; using the value bit without the enable bit may have no effect, while enabling stale values can force unintended analog/digital state.
- Several split fields represent wider values across registers, such as VCM hold time, VCO load values, or TX/RX calibration data; callers must compose them carefully.

Study notes: read this file as a hardware ABI surface. The useful pattern is register group plus field name, not algorithmic flow. For any driver change involving these symbols, trace both the address macro for the same register and the register-access helper that applies `MASK` and `SHIFT`. Cross-check lane 2 against lane 1/lane 3 patterns before assuming all lanes are identical, because visible field names are mostly repeated but not proof of full symmetry.
