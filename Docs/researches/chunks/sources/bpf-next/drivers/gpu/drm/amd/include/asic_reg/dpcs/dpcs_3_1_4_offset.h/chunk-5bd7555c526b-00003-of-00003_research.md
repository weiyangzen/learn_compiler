## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`

This chunk is the tail of a generated-style AMDGPU DPCS/DCIO register-offset header for DPCS 3.1.4. It contains only C preprocessor constants: no functions, structs, includes, or executable logic are visible. The chunk begins mid-definition, so the first visible line is incomplete.

Important symbol groups:

- `ixDPCSSYS_CR2_*`: indirect DPCS CR2 register indices for lane 3, raw common, raw lanes, always-on raw lanes, supervisor/common PLL controls, lane-generic controls, and raw lane-generic aliases.
- `ixDPCSSYS_CR2_RAWLANE{0..3}_*`: repeated per-lane register windows, each offset by `0x100` from the previous lane, covering PCS/PMA crossbar, FSM status, IRQ controls, TX/RX control, and ATE override registers.
- `ixDPCSSYS_CR2_RAWAONLANE{0..3}_*`: repeated always-on lane diagnostics/adaptation/calibration register windows, also using regular `0x100` lane spacing.
- `ixDPCSSYS_CR2_RAWAONLANEX_*`, `ixDPCSSYS_CR2_LANEX_*`, and `ixDPCSSYS_CR2_RAWLANEX_*`: lane-generic alias windows, likely for code paths that address a selected lane through an indexed/generic lane aperture.
- `reg*` macros: direct display-decoder register offsets, generally paired with `*_BASE_IDX` set to `2`.

Visible address blocks include DCIO display decoder, GPIO/DDC/HPD/AUX controls, RDPCS TX blocks, DPCSSYS CR address/data windows, UNIPHY reserved macro-control ranges, RDPCS pipe controls, and panel power sequencing blocks.

Integration role: this header supplies symbolic register addresses for AMD display driver code that programs DPCS/DCIO hardware. The `regDPCSSYS_CR{0,1,2}_DPCSSYS_CR_ADDR/DATA` macros expose the indirect CR address/data ports, while the `ixDPCSSYS_CR2_*` constants name the values written through those ports. The `BASE_IDX` constants are part of AMDGPU’s register access convention for selecting the correct register base.

Notable risks and study points:

- Many direct `reg*` names intentionally alias the same numeric offsets across semantic blocks, e.g. RDPCS TX CR address/data and DPCSSYS CR address/data. Treat duplicate values as hardware aliases unless proven otherwise.
- UNIPHY reserved ranges overlap named RDPCS TX ranges in this chunk, so tooling that assumes unique register names per address could report false conflicts.
- No bit masks or field shifts are present here; correct use requires companion field-definition headers or hardware documentation.
- The file is likely generated from ASIC register metadata. Manual edits risk breaking silicon-specific register programming.
- Reserved symbols such as `UNIPHY_MACRO_CNTL_RESERVED*` still carry ABI/tooling value because driver tables or debug tooling may reference them by name.
