# Chunk Research: chunk_cc572804e620_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 15202-17720

## Scope

This chunk is a generated AMD DCN 3.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, includes, conditionals, or executable statements. The macros define bit positions (`__SHIFT`) and unshifted masks (`_MASK`) for MPC/MPCC register fields used by AMD display register helpers.

The chunk starts mid-address-block in the tail of `dcn_dc_mpc_mpcc1_dispdec`, covering the end of `MPCC1` background, OGAM memory-power, and status fields. It then covers complete `MPCC2` and `MPCC3` compositor blocks, the shared `dcn_dc_mpc_mpc_cfg_dispdec` MPC configuration/status block, complete `MPCC_OGAM0`, `MPCC_OGAM1`, and `MPCC_OGAM2` output-gamma/gamut blocks, and most of `MPCC_OGAM3`. It ends after `MPCC_OGAM3_MPC_GAMUT_REMAP_C11_C12_B`; the remaining `MPCC_OGAM3` B-bank gamut-remap coefficient macros continue after this chunk.

## APIs And Exports

The exported surface is a macro API consumed by register tables and helpers elsewhere in the AMDGPU display code:

- `<REGISTER>__<FIELD>__SHIFT` gives a field offset within a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK` gives the field mask before shifting or extraction.
- `// addressBlock:` comments identify generated hardware address blocks; they are not compiled symbols.
- Register comments such as `//MPCC2_MPCC_CONTROL` group the following field macros.

Major macro groups in this range:

- `MPCC1` tail: `MPCC_BG_G_Y`, `MPCC_BG_B_CB`, `MPCC_MEM_PWR_CTRL`, and `MPCC_STATUS`.
- `MPCC2` and `MPCC3`: top/bottom mux selection, OPP routing, blend/control modes, stereo/multiview control, update-lock selection/status, top/bottom gains, movable color-management location, background color channels, OGAM memory power control, and idle/busy/disabled status.
- `MPC` shared config: `MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`, `MPC_CRC_*`, bypass background colors, host-read throttling, DPP/OPP/MPCC/DWB pending status, per-pipe vupdate lock set bits, and `MPC_DWB0_MUX`.
- `MPCC_OGAM0` through `MPCC_OGAM3`: output-gamma control, LUT index/data/control, RAM A and RAM B piecewise-linear region descriptors, channel offsets, start/end bases and slopes, gamut remap coefficient format/mode, and 3x4 gamut-remap matrix coefficient registers for A and B banks.

The repeated OGAM blocks use the same field layout with instance-numbered prefixes. `MPCC_OGAM0`, `MPCC_OGAM1`, and `MPCC_OGAM2` are complete in this chunk. `MPCC_OGAM3` is complete through RAM A/RAM B and the A-bank gamut-remap matrix, but only starts the B-bank gamut-remap matrix before the line-range boundary.

## Control Flow

There is no local control flow. Ordering is declarative and generated:

1. Address-block comments introduce a register block.
2. Register comments introduce a register.
3. Shift macros usually precede mask macros for each field.
4. Repeated instances duplicate layouts with numbered prefixes (`MPCC2`, `MPCC3`, `MPCC_OGAM0` to `MPCC_OGAM3`).

Runtime behavior appears only when other display code includes this header and combines these constants with companion register-address macros through helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_WAIT`, and the `SR`/`SF` table macros.

## State Model

The constants describe hardware-visible MMIO state, not software-owned storage.

`MPCC2` and `MPCC3` define compositor state: layer routing through top/bottom selectors, OPP assignment, blend mode, alpha blend mode, premultiplied-alpha behavior, active-overlap-only blending, background bits-per-component, bottom gain mode, global alpha/gain, stereo mode controls, update-lock targeting and status, per-layer gain values, movable color-management placement, background RGB/YCbCr values, OGAM SRAM power state, and MPCC idle/busy/disabled state.

The shared `MPC` block defines global display composition state: display clock gating/test clock selection, soft resets for MPCC0-3 and MPC sub-blocks, CRC enable/continuous/stereo/interlace/source/update-lock controls, CRC result readback, bypass background color channels, host read rate control, DPP surface/config/cursor update-pending bits, OPP/MPCC/DWB pending bits, vupdate lock-set bits for address/config/cursor combinations per pipe, and DWB0 mux selection/status.

The `MPCC_OGAM*` blocks define per-MPCC output gamma and gamut state. Each instance has:

- Mode/select/current-state fields for OGAM enable/configuration.
- LUT index/data/control fields for host read/write of LUT entries, including write color mask, read color select/debug, host select, and config mode.
- RAM A and RAM B region programming for blue, green, and red channels: start value, start segment, start slope, start base, end base, end value, end slope, channel offset, and paired region records from regions `0_1` through `32_33`.
- Gamut-remap control fields and 16-bit-packed coefficient registers for C11/C12, C13/C14, C21/C22, C23/C24, C31/C32, and C33/C34 in A and B banks.

Several fields expose status or current-state readback (`*_CURRENT`, `*_STATUS`, `MPCC_IDLE`, `MPCC_BUSY`, `MPCC_DISABLED`, `MPC_DWB0_MUX_STATUS`) alongside writable control fields. This header does not encode access policy or side effects.

## Dependencies

This chunk depends on external generated and handwritten AMD display infrastructure:

- Companion offset/address headers provide the actual MMIO register addresses; this `sh_mask` slice only provides field encodings.
- AMD DC register helper macros consume these constants for masked reads/writes and polling.
- `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h` references many fields from this chunk through `SF(...)` register-field table entries, including `MPCC_OGAM0_*`, `MPCC_GAMUT_REMAP_*`, and `MPC_DWB0_MUX`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c` uses `MPC_DWB0_MUX` and `MPC_DWB0_MUX_STATUS` through `REG_UPDATE`/`REG_GET` style helpers for DWB mux programming and status checks.
- Resource code registers MPC CRC-related fields through `SR(MPC_CRC_CTRL)` style tables; the CRC bit definitions here supply the field encodings.
- Hardware documentation or generated enum headers are required for semantic values of multi-bit fields such as blend modes, stereo modes, OGAM LUT mode/select, CRC source selections, mux selections, memory power force/low-power modes, and gamut coefficient format.

## Risks And Fragility

- Boundary incompleteness: the chunk begins after the start of `MPCC1`; related `MPCC1` selector/control/gain fields are in a previous chunk. It also ends before the remainder of `MPCC_OGAM3` B-bank gamut-remap registers.
- Generated repetition can hide instance-specific errors. `MPCC_OGAM0` through `MPCC_OGAM3` are structurally similar, and incorrect copy assumptions can program the wrong MPCC instance while still using valid macro names.
- Mask/shift pairs must stay coupled. A correct-looking `_MASK` with the wrong `__SHIFT`, or vice versa, can corrupt adjacent register fields.
- Several generated field names end in `MASK`, producing macro names with `MASK_MASK` such as `MPCC_OGAM_LUT_WRITE_COLOR_MASK_MASK` and `MPC_CRC_MASK_MASK`. Scripts that strip suffixes naively may mishandle these intentional names.
- High-bit masks such as `0x80000000L` and full upper-half masks such as `0xFFFF0000L` should be treated as unsigned 32-bit register masks by consumers; signed `long` assumptions are risky.
- Status/current fields and control fields share registers in several places. Read-modify-write code must preserve unrelated fields and respect hardware semantics not visible in this header.
- OGAM region tables pack paired region descriptors at fixed bit positions: region N offset/segments are low fields and region N+1 offset/segments are upper fields. Off-by-one indexing or RAM A/RAM B confusion would still produce syntactically valid writes to wrong fields.

## Unresolved Cross-Chunk References

- Previous chunk: the earlier `MPCC1` register fields before `MPCC1_MPCC_BG_G_Y` are outside this range, including the rest of the `dcn_dc_mpc_mpcc1_dispdec` block.
- Previous chunks or companion files: `MPCC0`, `MPC_OUT*`, and other MPC/MPCC address blocks referenced by `dcn32_mpc.h` are not visible here.
- Next chunk: `MPCC_OGAM3_MPC_GAMUT_REMAP_C13_C14_B`, `C21_C22_B`, `C23_C24_B`, `C31_C32_B`, and `C33_C34_B` continue after line 17720.
- Next chunk: the following address block starts after the completion of `MPCC_OGAM3`; based on nearby context this likely moves into `MPCC_MCM0` shaper/3D LUT macros, which are not part of this chunk.
- External context: register offsets, reset values, read/write permissions, write-one-to-clear behavior, and enum value meanings are not present in this line range.
