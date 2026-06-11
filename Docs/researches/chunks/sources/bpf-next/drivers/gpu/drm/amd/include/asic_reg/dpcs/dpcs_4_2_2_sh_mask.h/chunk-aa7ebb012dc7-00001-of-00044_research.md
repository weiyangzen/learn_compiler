## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is an AMDGPU DRM ASIC register bitfield header for DPCS 4.2.2. It contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` values for hardware registers. The file is guarded by `_dpcs_4_2_2_SH_MASK_HEADER` and carries an MIT SPDX tag.

Important symbol families visible here:

- `DPCSSYS_CR[0-4]_DPCSSYS_CR_ADDR/DATA`: 16-bit CR address/data fields, likely shared access windows for DPCS TX control registers.
- `PWRSEQ0_*` and `PWRSEQ1_*`: panel power sequencing and backlight PWM fields. These include GPIO enable/control/mask/readback-style fields, `PANEL_PWRSEQ_CNTL`, state reporting, power-up/down delays, reference dividers, PWM period/count/control, lock/update bits, and spare fields.
- `RDPCSTX[0-3]_*`: repeated DisplayPort/USB-C related transmitter register bitfields. The visible complete groups for TX0-TX2, and partial TX3, cover reset, SRAM power, clocks, interrupts, CR address/data, PLL update controls, PHY control, lane enable/status, DPALT access/blocking, debug/OCLA selection, byte ordering, and fuse/calibration fields.
- Per-lane fields are packed consistently in 8-bit or nibble-style lanes, for example `PHY_CNTL3` groups lane 0 at bits 0-5, lane 1 at 8-13, lane 2 at 16-21, lane 3 at 24-29.

Dependencies are purely C preprocessor based. This header depends on consumers knowing the corresponding register addresses, likely from a paired offset/header file. It does not include other headers and defines no functions, types, enums, or data objects.

Integration role: driver code can include this file to construct register reads/writes with masked bit operations. These macros are ABI/binary-tooling relevant because each numeric mask and shift maps directly to hardware-visible register layout. Any generated register accessor, diagnostics tool, or bring-up code using this header relies on exact bit positions.

Risks:

- This is generated-style hardware description; manual edits are high risk because a one-bit mask or shift error can break display power sequencing, link bring-up, PLL programming, or PHY reset sequencing.
- Many symbol names contain repeated tokens like `MASK_MASK`, which are intentional for fields named `*_MASK`; tooling should not “clean up” these names.
- Repeated TX blocks are nearly identical, so copy/paste drift is hard to spot. Consumers should select the correct TX instance prefix.
- The chunk ends mid-definition inside `RDPCSTX3_RDPCSTX_CLOCK_CNTL`, so this is not a complete view of the file.

Study notes: read this alongside the corresponding register-offset header and the AMD display code that uses `REG_SET`, `REG_UPDATE`, or similar macros. Focus on the naming convention: `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For debugging, group fields by addressBlock comments rather than scanning the flat macro list.
