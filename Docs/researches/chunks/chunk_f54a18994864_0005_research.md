# Chunk Research: chunk_f54a18994864_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 10076-12613

## Scope

This chunk is a middle slice of the generated AMD DCN 4.1.0 shift/mask register-field header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts in the middle of the `HUBP3_DCHUBP_CNTL` field list, with only the final mask definitions visible for that register. It then covers the end of the HUBP3 field definitions, the full visible `HUBPREQ3`, `HUBPRET3`, and `CURSOR0_3` address blocks, and a large part of DPP0 field definitions (`CNVC_CFG0`, `CM_CUR0`, `DSCL0`, `CM0`, `DPP_TOP0`). It ends inside the DPP1 `CNVC_CFG1_PRE_REALPHA` register group after the first shift macro; the remaining shift/mask macros for that register are in the next chunk.

The visible range contains 2,110 `#define` lines: 1,053 `__SHIFT` constants, 1,057 `_MASK` constants, and field definitions for about 396 register names. The shift/mask count mismatch is caused by chunk boundaries cutting register groups.

## APIs And Data Defined

- The public API surface is a generated macro namespace shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift constants hold the bit position of a field within a 32-bit MMIO register, for example `HUBP3_HUBP_CLK_CNTL__HUBP_CLOCK_ENABLE__SHIFT 0x0`.
- Mask constants hold the field mask in register position, for example `HUBP3_HUBP_CLK_CNTL__HUBP_TEST_CLK_SEL_MASK 0xF0000000L`.
- These macros are paired with the matching DCN 4.1.0 offset header. The offset header identifies a register address; this header identifies the bitfields within that register.

Major visible register families:

- HUBP3 tail fields: hubp clock gating/status, virtual memory page config, MALL/cache controls, SUBVP/MALL status, DCFCLK/DPPCLK measurement windows, and the tail masks for `HUBP3_DCHUBP_CNTL`.
- `HUBPREQ3`: surface pitch, VMID, primary/secondary luma/chroma surface addresses, DCC/TMZ surface control, flip control/interrupt/status, in-use/earliest-in-use addresses, expansion modes, TTU/QoS, VM/TLB aperture, blanking/destination/prefetch timing, vblank/flip/nominal delivery parameters, cursor request timing, request memory power, UCLK p-state force, and multiword status registers.
- `HUBPRET3`: return/read-line control, memory power control/status, read-line counters/status, and interrupt status/clear/mask fields.
- `CURSOR0_3`: cursor enable/control, surface address, size/position/hot spot, stereo controls, cursor memory power, DMDATA address/control/QoS/status/software access, and HUBP 3DLUT address/control/DLG parameters.
- DPP0 converter/color/scaler/top blocks: `CNVC_CFG0` format conversion, keying, alpha, pre-CSC matrices, degamma/realpha; `CM_CUR0` cursor color/matrix controls; `DSCL0` scaler coefficient RAM, mode/tap/init, line-buffer, autocal, EASF/sharpness/filter parameters, and scaler memory power; `CM0` post-CSC, gamma correction LUT/RAM A and B regions, HDR multiplier, memory power, dealpha, coefficient format, and debug index/data; `DPP_TOP0` control, soft reset, CRC value/control, and host-read control.
- Beginning of DPP1 converter block: `CNVC_CFG1` mirrors the visible `CNVC_CFG0` converter fields through the first `CNVC_CFG1_PRE_REALPHA` shift macro.

## Control Flow

There is no runtime control flow in this chunk. The control-flow relevance is indirect:

1. A DCN 4.1.0 implementation file includes `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Register-table macros paste a register token and field token into the generated `__SHIFT` and `_MASK` names.
3. Field update helpers combine an MMIO register offset with the field mask and shift to read, update, or write specific hardware bits.
4. Higher-level display code uses those helpers while enabling planes, programming surfaces, changing flips, configuring VM requests, programming cursor state, setting scaler/filter/color state, collecting CRCs, or handling power/status fields.

Thus, this chunk does not branch by itself, but its constants steer later MMIO field updates. A wrong shift or mask changes which hardware bits are tested or modified by display control paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used by consumers to interpret and modify DCN hardware registers.
- State affected by consumers includes HUBP3 request/clock/MALL status, HUBPREQ3 surface addresses and flip state, VM/TLB request behavior, memory power state, cursor and DMDATA state, scaler coefficients and sharpening/filter state, color-conversion matrices, gamma-correction RAM region programming, DPP soft reset/CRC state, and converter alpha/keying controls.
- Several fields are status or clear-style bits, such as flip interrupt clear/status, VM fault/underflow clear, HUBPRET interrupt clear, MALL status, DPP CRC pending/state, and memory power status fields. Consumers must distinguish write-one-to-clear/status semantics from normal configuration fields; this header supplies bit positions only, not access semantics.
- Repeated instance naming is part of the state contract. For example, `CNVC_CFG0` and `CNVC_CFG1` have parallel field names for different DPP instances, while `HUBPREQ3`/`HUBPRET3`/`CURSOR0_3` are tied to the HUBP3 pipeline.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/*.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` include the DCN 4.1.0 generated offset and shift/mask headers.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; it supplies `mm...` register offsets and base indexes for the register names whose fields are defined here.
- Display register-list macros in shared DC code depend on exact token names. Patterns such as `TF_SF(<REGISTER>, <FIELD>, mask_sh)` and related register-field macros expand through these generated shift/mask definitions.
- The hardware semantics come from the DCN 4.1.0 register specification or generator inputs, not from this header. This chunk exposes bit layout, but not value enumerations, reset values, side effects, or ordering requirements.
- Neighbor ASIC headers for other DCN versions have similar field namespaces, but the DCN 4.1.0 header is the authoritative contract for dcn401 consumers.

## Risks And Invariants

- Exact generated-map fidelity is the primary invariant. Changing a hex mask, shift value, register prefix, or field suffix can compile cleanly while causing wrong MMIO bits to be read or written.
- Shift/mask pairs must remain paired by field name. This chunk starts after the `HUBP3_DCHUBP_CNTL` shift definitions and ends before the rest of `CNVC_CFG1_PRE_REALPHA`, so local pair-count checks must account for cross-chunk continuation.
- Token spelling is an API. The double-underscore convention and suffixes `__SHIFT` and `_MASK` are consumed by macro token pasting; cosmetic renames are source-breaking.
- Instance numbers are significant. Copying `CNVC_CFG0` fields into `CNVC_CFG1`, or `DSCL0`/`CM0` fields into another DPP instance without changing prefixes consistently, would target the wrong pipeline.
- Many fields are multi-bit packed values, such as QoS levels, region LUT offsets, matrix coefficients, scale ratios, and address-high/VMID fields. Mask width must match hardware encoding; off-by-one masks can corrupt adjacent fields.
- Some fields represent status/clear/interrupt behavior. A consumer that writes a field using only mask/shift information without respecting hardware access semantics can clear sticky state or fail to acknowledge interrupts.
- The header is generated-style data. Manual edits are high risk unless validated against the source register database and matching offset header.

## Unresolved Cross-Chunk References

- Lines before 10076 contain the beginning of `HUBP3_DCHUBP_CNTL`, including its field shift definitions and earlier masks.
- Lines after 12613 contain the rest of `CNVC_CFG1_PRE_REALPHA` and the following DPP1 color/scaler/top register-field definitions.
- The matching `dcn_4_1_0_offset.h` register offsets and base indexes are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The consuming register-table definitions and read/write helper implementations are outside this range, primarily in shared AMD display DC code and dcn401-specific resource/clock/IRQ/GPIO/DMUB files.
- Field value enumerations, reset values, write-one-to-clear behavior, latch timing, and programming order constraints are not visible in this generated shift/mask slice.
