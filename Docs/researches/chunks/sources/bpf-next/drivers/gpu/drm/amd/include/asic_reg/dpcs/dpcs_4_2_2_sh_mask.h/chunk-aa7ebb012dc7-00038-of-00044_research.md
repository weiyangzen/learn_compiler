## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register field header. It defines C preprocessor constants for DPCS 4.2.2 register bit shifts and masks, focused on CR4 lane 1 tail definitions and a large run of CR4 lane 2 digital/analog PHY control fields. There are no functions, structs, includes, or executable logic visible; the file’s role is symbolic register access support.

Important symbol pattern:

- Every field appears as paired macros: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Masks are mostly 16-bit register fields, written as long hex constants such as `0x00000001L`, `0x0000FF00L`, or `0x0000FFFFL`.
- Register groups visible include:
  - `DPCSSYS_CR4_LANE1_ANA_*`: lane 1 analog TX/RX residual definitions.
  - `DPCSSYS_CR4_LANE2_DIG_ASIC_*`: lane 2 ASIC-facing digital override/input/output fields.
  - `DPCSSYS_CR4_LANE2_DIG_TX_PWRCTL_*`: TX power state, timing, DCC DAC, and clock alignment controls.
  - `DPCSSYS_CR4_LANE2_DIG_RX_PWRCTL_*`: RX power state and timing controls.
  - `DPCSSYS_CR4_LANE2_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
  - `DPCSSYS_CR4_LANE2_DIG_RX_CDR_*`: CDR/DPLL control and status fields.
  - `DPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for CTLE, VGA, ATT, DFE taps, slicers, DAC offsets, and reset.
  - `DPCSSYS_CR4_LANE2_DIG_ANA_*` and `DPCSSYS_CR4_LANE2_ANA_*`: digital-to-analog override/status and analog TX/RX controls.

Integration role: driver code elsewhere can use these macros to pack, mask, shift, read, and write hardware register fields without hard-coding bit positions. The naming suggests these are paired with a separate address header for actual register offsets.

Dependencies are implicit: this header depends on consumers using C preprocessor macros and AMDGPU register access helpers. No direct dependencies are visible in this chunk.

Risks and pitfalls:

- This is hardware ABI data. Incorrect shifts or masks can cause invalid MMIO programming, PHY bring-up failures, link instability, calibration errors, or silent display/link bugs.
- Many fields are reserved or named `NC*`; consumers should preserve reserved bits unless hardware documentation says otherwise.
- Some fields span nontrivial widths, for example `TX_MAIN_CURSOR`, `RX_VCO_LD_VAL`, `RX_ANA_CDR_FREQ_TUNE`, and DFE/adaptation codes. Callers must shift values after range-checking.
- The chunk begins and ends mid-file; the first visible line is a truncated macro fragment and the last visible macro lacks its mask value, so this chunk alone is not sufficient to validate file syntax.
- Repeated lane patterns imply copy/generated content; editing manually risks lane-to-lane inconsistencies.

Study notes: read this as a register map, not as conventional program logic. Useful anchors are the prefixes: `OVRD` controls manual override paths, `PSTATE` groups power-state behavior, `PWRUP_TIME` encodes sequencing delays, `STAT`/`STATUS` expose readback, `ADPTCTL` controls receiver adaptation, and `ANA_*` bridges digital controls into analog PHY behavior.
