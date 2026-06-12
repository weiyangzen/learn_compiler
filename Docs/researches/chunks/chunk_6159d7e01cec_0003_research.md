# Chunk Research: chunk_6159d7e01cec_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 5326-7971

## Scope

This chunk is a generated DCN 1.0 register-offset header slice. It contains preprocessor constants only: `mm...` register names mapped to MMIO/register offsets plus matching `..._BASE_IDX` constants for address-space selection. There are no C functions, structs, enums, or executable statements in this range.

The visible span starts in the tail of a CM3 color-management block at `mmCM3_CM_CMOUT_RANDOM_SEEDS` (`0x1082`) and ends inside the `dce_dc_dio_dp_aux1_dispdec` address block at `mmDP_AUX1_AUX_DPHY_TX_CONTROL` (`0x1f75`). Within the requested range there are 2,399 `#define` lines: 1,200 register-offset macros and 1,199 visible `_BASE_IDX` macros. The mismatch is because line 7971 includes a register macro whose paired `_BASE_IDX` is on line 7972, outside the chunk.

## APIs And Data Defined

- The chunk exports C preprocessor macro names used as the low-level register API for AMD DCN 1.0 display code.
- Every complete register entry follows the pattern `#define mmREGISTER_NAME 0x...` and `#define mmREGISTER_NAME_BASE_IDX 2` in this chunk. The base index is consistently `2` for all visible complete entries, indicating the same register base/address aperture category for these DCN display blocks.
- Address blocks visible in this range include:
  - DPP3 performance monitor tail: `DC_PERFMON15_*`.
  - MPC/MPCC composition registers: `MPCC0_*` through `MPCC3_*`, `MPC_*`, update-lock set registers for address and cursor paths, and `DC_PERFMON16_*`.
  - ABM/backlight blocks: `ABM0_*` and `ABM1_*`, including PWM levels, ambient/user/target/current duty values, ACE/HG/LS controls and histogram/result registers.
  - OPP/FMT output pixel processor blocks for pipes 0-5: `FMT0_*` through `FMT5_*`, `OPPBUF*`, `OPP_PIPE*`, CRC registers, OPP top, and `DC_PERFMON17_*`.
  - ODM and OPTC timing blocks: `ODM0_*` through `ODM5_*`, `OTG0_*` through `OTG5_*`, OPTC misc, and `DC_PERFMON18_*`.
  - DIO/display I/O blocks: DAC, DOUT I2C, generic I2C, DIO scratch/memory-power/clock/reset/interrupt registers, HPD0-HPD5 hot-plug detect registers, `DC_PERFMON19_*`, full DP AUX0 register group, and the beginning of DP AUX1.

## Control Flow

There is no direct runtime control flow. These macros become constants consumed by AMD display driver initialization tables and register-access helpers.

The implied control flow is hardware-control flow in consumers: display resource setup and per-block constructors select register tables for a DCN generation, then higher-level modules use helpers/macros such as `REG(...)`, `SF(...)`, `OPP_SF(...)`, `ABM_SF(...)`, `AUX_SF(...)`, and array forms to read or write the physical registers named here. For example, the chunk's families are referenced by DCN/DCE MPC composition code, OPP formatting code, OPTC timing code, ABM/backlight code, AUX/DDC code, HPD interrupt handling, GPIO translation, and resource setup.

## State And Data Effects

- The header itself has no state and performs no reads or writes.
- The constants define the addresses used by stateful display hardware programming. Incorrect values would redirect MMIO operations to the wrong DCN register.
- Affected hardware state categories include MPCC layer selection and blending, MPC muxing/CRC/performance counters, ABM/PWM backlight and histogram state, OPP formatting/dithering/CRC/output buffers, OTG timing/blanking/vertical interrupt/CRC/state-machine registers, DIO power/clock/reset and scratch registers, HPD interrupt/sense registers, and AUX channel control/status/data.
- Several blocks are replicated per hardware instance. Consumers rely on suffix-numbered macro families (`MPCC0..3`, `FMT0..5`, `OTG0..5`, `HPD0..5`, `DP_AUX0..1`) preserving both naming regularity and offset spacing.

## Dependencies

- The file is protected by the broader `_dcn_1_0_OFFSET_HEADER` include guard, declared near the top of `dcn_1_0_offset.h`.
- Bit-field masks and shifts are not in this chunk; consumers pair these offset macros with `dcn_1_0_sh_mask.h`.
- Direct includes of this offset header appear in DCN 1.0 IRQ, GPIO, resource, and related display modules, including `irq_service_dcn10.c`, `hw_factory_dcn10.c`, `hw_translate_dcn10.c`, `hw_translate_dcn20.c`, and `dcn10_resource.c`.
- The macro naming scheme must match downstream register-table macros in display headers such as `dcn10_mpc.h`, `dcn10_optc.h`, `dcn10_opp.h`, `dce_abm.h`, `dce_aux.h`, and IRQ/GPIO translation code.
- This chunk depends on neighboring generated offset-header chunks for register blocks that start before or continue after the requested range.

## Risks And Invariants

- This is generated hardware contract data. Manual edits are risky because the numeric values must match DCN 1.0 ASIC register maps exactly.
- The `_BASE_IDX` pairing invariant is important. Most visible registers have an immediate paired `*_BASE_IDX`; line 7971 is a chunk-boundary exception, not a source inconsistency, because its pair appears on line 7972.
- Suffix families must remain aligned. For repeated blocks, corresponding registers across instances should retain stable ordering and expected stride patterns, such as HPD base addresses `0x0, 0x20, ...`, OTG base addresses `0x0, 0x200, ...`, OPP pipe base addresses `0x0, 0x168, ...`, and DP AUX base addresses `0x0` and `0x70`.
- Macro names are public within the driver build. Renaming a register macro without updating all `REG`/field-table consumers will break compilation; changing only the numeric offset can compile but break hardware behavior.
- The header provides offsets only, not access permissions, sequencing, reset timing, or field meanings. Correct programming order is enforced in consumers and hardware specs, not here.

## Unresolved Cross-Chunk References

- The chunk begins after the start of the CM3 address block, so the full CM3 color-management register group is outside this range.
- The DP AUX1 block continues after line 7971; `mmDP_AUX1_AUX_DPHY_TX_CONTROL_BASE_IDX` and subsequent AUX1 RX/status/GTC macros are outside this chunk.
- Mask/shift definitions for all registers in this range are in `dcn_1_0_sh_mask.h`, not in this offset header range.
- Higher-level register tables and access routines that define how these offsets are used are outside this chunk.
- Validation against the authoritative ASIC register database or generator is not visible here.
