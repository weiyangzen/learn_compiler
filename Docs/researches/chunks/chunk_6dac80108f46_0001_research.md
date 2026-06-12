# Chunk Research: chunk_6dac80108f46_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 1-2387

## Scope

This chunk is the opening slice of the generated AMD DPCS 4.2.3 shift/mask header. It starts with the AMD MIT-style license and opens the `_dpcs_4_2_3_SH_MASK_HEADER` include guard, then defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible address blocks cover DPCSSYS CR access windows 0-4, PWRSEQ instances 0-1, complete RDPCSTX instances 0-2, and the beginning of RDPCSTX3. The chunk ends inside `RDPCSTX3_RDPCSTX_CLOCK_CNTL` after two visible `__SHIFT` definitions, so that register and the RDPCSTX3 instance continue in a later chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within this range there are 2,161 `#define` lines: 1,081 `__SHIFT` field-position macros, 1,079 `_MASK` field-mask macros, and the include-guard macro.
- DPCSSYS CR blocks define simple 16-bit CR address/data windows for instances `CR0` through `CR4`: `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA`, both at shift `0x0` with mask `0x0000FFFFL`.
- PWRSEQ0 and PWRSEQ1 define identical panel/backlight power sequencing field layouts. Visible registers include GPIO enable/control/mask/A-Y state, panel power sequence control/state/delays, reference dividers, PWM control and period fields, group lock fields, and spare fields.
- RDPCSTX0, RDPCSTX1, and RDPCSTX2 each define the same transmitter bitfield families with instance-specific prefixes. Major register groups include `RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, PLL update data/address overrides, CR address/data, SRAM control, scratch/spare, DPALT block control, debug configuration, PHY control registers 0-17, PHY fuse registers, RX load values, DMCU DPALT PHY control, DPALT access control, OCLA debug selection, lane byte-order control, and PLL update override registers.
- The beginning of RDPCSTX3 defines `RDPCSTX3_RDPCSTX_CNTL` completely and starts `RDPCSTX3_RDPCSTX_CLOCK_CNTL` with `RDPCS_EXT_REFCLK_EN` and `RDPCS_TX0_CLK_EN` shift constants only.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by AMD display driver code through token-pasting register-field helper macros.

The typical consuming flow is:

1. A DCN 3.1.6 implementation includes `dpcs_4_2_3_offset.h` for register offsets and this file for field shifts/masks.
2. Register-table macros paste a register token and field token into names shaped like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. Helper macros such as `SE_SF(...)`, `REG_SET`, `REG_UPDATE`, or related display register access helpers use the shift/mask pair to pack, clear, update, or decode fields in MMIO register values.
4. The resulting values drive panel power sequencing, backlight PWM, DPCS transmitter reset/clocking/FIFO behavior, DPALT state, PHY lane configuration, interrupt clear/mask behavior, and debug/status reads.

This chunk therefore influences runtime behavior indirectly. A wrong shift or mask can make otherwise valid driver code modify the wrong hardware bitfield.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register fields and are paired with offsets from `dpcs_4_2_3_offset.h`.
- Consumer-visible hardware state includes panel DIGON/BLON/SYNCEN sequencing, backlight PWM period/duty configuration, GPIO power-sequence control, RDPCS soft resets, SRAM and TX clock gating, FIFO lane enable/start bits, interrupt status/clear/mask bits, CR access windows, PLL update handshakes, DPALT disable/access status, PHY per-lane control/status, fuse-derived PHY data, generic bus debug fields, and lane byte order.
- RDPCSTX0-2 share a repeated register shape. Instance identity comes from the register prefix and matching offset header, not from any local runtime object in this file.
- Several registers contain full-width masks such as scratch/spare and PLL update override data fields. Consumers should treat those as raw register payloads rather than named subfields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and this header, and defines the `DPCS_BASE__INST0_SEG*` segment constants used with the generated offsets.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; it supplies `reg...` addresses and `reg..._BASE_IDX` values for the registers whose fields are described here.
- Display register helper infrastructure such as `reg_helper.h` and field-list macros consume the shift/mask names. For example, `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` references `RDPCSTX0_RDPCSTX_PHY_CNTL6` and `RDPCS_PHY_DPALT_DISABLE` through `SE_SF(...)`.
- Related generated DPCS headers for adjacent ASIC/IP versions, such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and earlier DPCS versions, provide similar but not necessarily identical field layouts. They are useful comparisons but not substitutes for this ASIC contract.

## Risks And Invariants

- The core invariant is exact generated-register-map fidelity. Any numeric change to a shift or mask can silently redirect a register update to the wrong bitfield.
- Shift and mask names must remain token-paste compatible. Renaming a register prefix, field token, `__SHIFT` suffix, or `_MASK` suffix can break consumers at compile time even if the numeric value is unchanged.
- Shift/mask pairs are expected for most fields, but this chunk ends before the masks for `RDPCSTX3_RDPCSTX_CLOCK_CNTL`, so a chunk-local pair checker must account for the boundary.
- Repeated RDPCSTX instance blocks must stay instance-aligned. Copying a field from `RDPCSTX0` into `RDPCSTX1`, `RDPCSTX2`, or `RDPCSTX3` with the wrong prefix would compile only when the consumer also uses that wrong token, and would then target the wrong hardware instance when paired with offsets.
- PWRSEQ0 and PWRSEQ1 are structurally duplicated. The duplicate field layout appears intentional; duplicate-value or duplicate-name analyses should compare within the same register instance, not across separate PWRSEQ instances.
- Several fields describe resets, clock enables, interrupt clears, and PHY/PLL controls. Incorrect masks in these areas can cause display link bring-up failures, stuck reset/clock states, unhandled interrupts, or unsafe PHY programming.
- The include guard opens here but closes far later in the file. This requested line range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `RDPCSTX3_RDPCSTX_CLOCK_CNTL`, the rest of the RDPCSTX3 register set, later RDPCSTX instances/blocks, C10/C20 PHY blocks, and the final `#endif` are outside this chunk.
- The chunk does not include the matching offset definitions beyond what was inspected separately in `dpcs_4_2_3_offset.h`; absolute MMIO addresses still require offset/base-index pairing and the `DPCS_BASE__INST0_SEG*` values from consuming code.
- Field semantics beyond names, shifts, and masks are not documented here. Meaningful value ranges, write-one-to-clear behavior, reset defaults, and sequencing requirements must be inferred from hardware documentation or from consumers in display code.
- Consumers for many visible fields are outside this chunk. Especially unresolved are the exact call paths that program panel PWRSEQ fields, per-lane PHY fields, PLL update overrides, and RDPCS interrupt clear/mask fields.
