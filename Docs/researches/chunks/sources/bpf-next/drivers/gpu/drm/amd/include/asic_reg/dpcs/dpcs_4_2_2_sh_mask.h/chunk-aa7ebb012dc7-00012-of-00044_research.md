## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU DRM ASIC register bitfield header. It contains only C preprocessor constants: `__SHIFT` values and corresponding `_MASK` values for DPCS 4.2.2 display/PHY control registers. There are no functions, structs, enums, includes, or executable logic visible here.

Important symbol families visible:

- `DPCSSYS_CR1_SUP_DIG_ANA_*`: shared analog supervisor controls for MPLLB, RTUNE, bandgap/reference voltage, MPLLA/MPLLB PMIX, and analog status.
- `DPCSSYS_CR1_LANE0_*`: lane 0 digital/analog TX definitions, including ASIC override inputs/outputs, TX power states `P0/P0S/P1/P2`, TX power-up timing, DCC DAC access, clock alignment, LBERT, RX statistics, and analog TX override/equalization/status registers.
- `DPCSSYS_CR1_LANE1_*`: lane 1 definitions, mirroring much of lane 0 for TX plus adding extensive RX-side controls: RX overrides, EQ override/ASIC inputs, VCO calibration, CDR, DPLL bounds, adaptation control, slicer offsets, and status fields.
- Common bitfield pattern: each register comment is followed by `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; masks are mostly 16-bit register fields using `0x....L`.

Dependencies are implicit at the C preprocessor level only. Consumers are expected to include this header and combine these masks/shifts with register read-modify-write helpers elsewhere. The chunk itself does not define register addresses, accessors, or semantics beyond field names and bit locations.

Integration role: this file is hardware ABI/binary-tooling relevant because it encodes fixed bit positions for GPU MMIO/register programming. Driver code using these constants can program clocks, PLLs, TX/RX power states, lane overrides, equalization, calibration, loopback, LBERT test modes, and status counters without hard-coding numeric masks inline.

Risks and gotchas:

- This is a partial chunk: it starts mid-definition and ends mid-`DPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CTL1` block, so surrounding guards, includes, register address definitions, and remaining fields are not visible.
- Reserved fields are exposed as masks; writing reserved bits can be risky unless a caller intentionally preserves existing register values.
- Many fields repeat across lanes and register classes with identical local names, so the full macro prefix is essential.
- Some macro names preserve hardware/source naming quirks, such as `SHIFT_MASTER_LANE_ORVD_EN`; avoid “fixing” spelling unless regenerating the whole header.
- The constants use `L` suffixes and assume C integer promotion behavior; callers should use the project’s normal register helpers to avoid width/sign surprises.

Study notes: read this as a register map, not hand-written driver logic. The most useful way to navigate it is by subsystem prefix: `SUP_DIG_ANA` for shared analog/PLL controls, `LANE*_DIG_ASIC` for lane interface override/status plumbing, `TX_PWRCTL`/`RX_PWRCTL` for power sequencing, `RX_VCOCAL`/`RX_CDR` for receiver clock recovery, and `RX_ADPTCTL`/`RX_STAT` for adaptation and measurement.
