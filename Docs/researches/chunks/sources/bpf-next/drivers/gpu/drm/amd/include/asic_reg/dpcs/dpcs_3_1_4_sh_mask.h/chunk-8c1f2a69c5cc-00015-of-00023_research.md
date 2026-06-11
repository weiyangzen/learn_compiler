## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMDGPU DRM hardware register bitfield header for DPCS 3.1.4. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, types, includes, or runtime logic visible.

Important visible areas:

- `DPCSSYS_CR2_SUP_DIG_MPLLA/B_*`: MPLL A/B control fields for enable, dividers, VCO frequency, SSC, fractional-N numerator/rem/den fields, charge pump values, ASIC inputs, override inputs/outputs, power-control status, lock/stable timers, calibration, DAC range/output, and SSC spread type.
- `DPCSSYS_CR2_SUP_DIG_*`: supervisor-level override, prescaler, bandgap, ref clock, RTUNE config/status/set/stat counters, and analog status/override fields.
- `DPCSSYS_CR2_LANE0_*` and `DPCSSYS_CR2_LANE1_*`: per-lane TX/RX override, ASIC input/output, power-state, power-up timing, DCC DAC, TX clock alignment, LBERT, RX statistic/match/count controls, analog TX EQ/term/DCC/status fields.
- Most registers are modeled as 16-bit fields, with masks ending in `L`, e.g. `0xFFFFL`, `0x8000L`, `0x003FL`.

Dependencies are limited to the C preprocessor and consumers that know how to combine these masks/shifts with MMIO register reads/writes. The file’s integration role is to provide the authoritative bit layout used by AMD display/DPCS driver code when programming PHY, PLL, TX/RX lane, calibration, test, and status registers.

Risks and correctness concerns:

- This chunk starts and ends mid-file; the first line is a dangling macro tail and the last macro is truncated, so this partial view cannot establish file completeness.
- Reserved fields are explicitly named and masked. Driver code must preserve reserved bits during read-modify-write operations unless hardware documentation says otherwise.
- Similar A/B and lane0/lane1 macro blocks invite copy/paste mistakes; one visible spelling oddity is `SHIFT_MASTER_LANE_ORVD_EN`, which may be generated and ABI-stable despite the typo.
- Several multiword values are split across registers, such as SSC peak/stepsize and TX VCM/VBOOST timing; users must assemble/disassemble them with the exact visible bit slices.
- Since these names encode hardware ABI, renaming or “cleaning up” generated macros can break downstream code even if the numeric values are unchanged.

Study notes: treat this as a hardware contract, not ordinary application code. The key skill is reading register groups, pairing `*_SHIFT` with `*_MASK`, and recognizing override-enable fields that gate adjacent override values.
