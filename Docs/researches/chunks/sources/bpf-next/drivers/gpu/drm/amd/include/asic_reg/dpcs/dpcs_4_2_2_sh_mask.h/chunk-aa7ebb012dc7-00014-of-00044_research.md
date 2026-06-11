## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

Partial view of an AMD DRM ASIC register bitfield header for DPCS 4.2.2. The visible code is entirely C preprocessor metadata: each hardware register field has a `__SHIFT` and `__MASK` macro, mostly targeting 16-bit register layouts with `0x0000FFFFL`-style masks.

Purpose: provide symbolic bit positions and masks for low-level AMD display PHY/DPCS programming. Driver code can compose, extract, or update register fields without hard-coded numeric bit ranges.

Important symbols and areas visible:

- `DPCSSYS_CR1_LANE2_*`: lane 2 analog/digital RX/TX controls, including RX power overrides, VCO/CDR tuning, calibration muxes/DACs, AFE attenuation/VGA/CTLE, scope/slicer controls, signal-detect overrides, TX DCC calibration, TX power/clock/termination/equalization, and analog test bus fields.
- `DPCSSYS_CR1_LANE3_*`: begins lane 3 definitions, mirroring many lane 2 concepts plus ASIC-facing lane/TX/RX override inputs/outputs, TX power-state timing, DCC DAC control, TX clock alignment, LBERT test controls, RX statistic/match counters, and analog TX fields.
- `DPCSSYS_CR1_RAWCMN_*`: common/raw PHY controls for resets, MPLLA/MPLLB overrides, SSC controls, calibration disable overrides, MPLL state control, SRAM init/status, OCLA, supply analog overrides, firmware/PCS ID codes, RTUNE values, power-gating overrides, reference range override, and misc powerdown timing.
- `DPCSSYS_CR1_RAWLANE0_*`: raw lane 0 PCS transfer definitions for TX/RX override inputs, PCS inputs/outputs, adaptation status/FOM, direction fields, lane number, reserved registers, and ATE override bits.

Dependencies/integration role: this header depends only on the C preprocessor and is meant to be included by AMDGPU display/PHY code alongside corresponding register-address headers. The naming convention encodes register name and field name; consumers likely use these masks with register read-modify-write helpers.

Risks and cautions:

- Values are hardware ABI: changing any shift or mask can silently break register programming.
- Many fields are override enables paired with override values; setting a value without its `*_OVRD_EN` bit may have no effect, while setting enable bits incorrectly can force PHY behavior.
- Reserved/NC masks are present and should generally not be written as meaningful fields.
- Several multi-register fields are split, such as TX EQ pull enable/direction and TX power timing; callers must combine pieces carefully.
- The chunk starts and ends mid-file, so include guards, generator provenance, and full register coverage are not visible.

Study notes: read these macros by grouping on the prefix before the double underscore. The suffix after `__` is the bitfield; `__SHIFT` gives the least-significant bit and `__MASK` gives the occupied bits. Most visible registers are 16-bit fields, with repeated lane-specific blocks indicating a generated register spec rather than hand-authored logic.
