# Chunk Research: chunk_02783e89cc37_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 1-2511

## Scope

This chunk is the opening slice of the AMD DCE 12.0 register shift/mask header. It contains the MIT-style AMD license, the `_dce_12_0_SH_MASK_HEADER` include guard, and 2,133 `#define` constants for 316 visible register names.

The header is generated-style hardware metadata rather than executable logic. Each register field normally appears as a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`, the low-bit position of the field.
- `<REGISTER>__<FIELD>_MASK`, the pre-shifted bit mask for the field.

The range starts at the top of the file and ends in the middle of the `DCE_VERSION` register definition: `DCE_VERSION__MAJOR_VERSION__SHIFT` and `DCE_VERSION__MINOR_VERSION__SHIFT` are visible here, while the corresponding masks begin at line 2512 in the next chunk.

## APIs And Data Defined

The chunk exports preprocessor constants consumed by DCE 12.0 display code and low-level AMDGPU register code. It does not define C functions, structs, enums, storage objects, or inline helpers.

Major register groups visible in this chunk:

- VGA memory paging aliases: `dispdec_VGA_MEM_WRITE_PAGE_ADDR` and `dispdec_VGA_MEM_READ_PAGE_ADDR`.
- Display controller performance monitor blocks: `DC_PERFMON0`, `DC_PERFMON13`, `DC_PERFMON1`, and `DC_PERFMON9`, including counter control, state, interrupt/status, count-value, high, and low registers.
- Display PLL registers: `PPLL_VREG_CFG`, `PPLL_MODE_CNTL`, frequency control registers, bandwidth/coarse/fine controls, calibration, loop, refclk, clkout, DFT, analog, post-divide, observe, and update controls.
- PLL macro reserved registers: `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41`, each exposing a full-width `PLL_MACRO_CNTL_RESERVED*` field.
- MCIF writeback blocks: `MCIF_WB0`, `MCIF_WB1`, and `MCIF_WB2`, covering buffer-manager software control/status, per-buffer Y/C addresses and offsets, buffer status/status2, pitch, arbitration, SCLK change, VCE control, P-state latency/watermark control, clock gating, warm-up, self-refresh, QoS, and luma/chroma size.
- CWB blocks: `CWB0` and `CWB1`, covering capture/writeback control, fence parameters, CRC control, masks, and CRC results.
- Legacy VGA and indexed VGA-style ports: `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MODE_CONTROL`, surface/memory controls, HDP/cache controls, `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA interrupt/status registers, source select, CRTC/graphics/sequencer index/data ports, DAC ports, and generic VGA compatibility registers.
- DCCG and clock-control registers near the end of the chunk: PHY PLL pixel-clock resync controls for PHYPLL A-E, `DCFEV0/1_CRTC_PIXEL_RATE_CNTL`, SYMCLK low-power controls, DPREFCLK and REFCLK controls, MIPI clock control, DSICLK/REFCLK/DPREFCLK clock-gating delay controls, DCCG perf clock enables, DCCG deep-sleep DTO controls, audio DTO2 phase/modulo, AOMCLK enables, pin straps, and miscellaneous display straps.
- Partial `DCE_VERSION` field shifts, with masks outside this range.

Approximate group counts from the visible macros are: 512 `DC_PERFMON*` macros, 786 `MCIF_WB*` macros, 84 `CWB*` macros, 202 `PPLL*` macros, 84 `PLL_MACRO*` macros, 302 VGA-compatible macros, 146 DCCG/clock macros, and a small remainder for display-page, strap, and version registers.

## Control Flow

There is no runtime control flow in this range. The only compile-time control flow is the include guard:

- `_dce_12_0_SH_MASK_HEADER` prevents duplicate macro definitions when multiple DCE 12.0 implementation files include this header.
- No conditional feature selection, register-family branching, or macro-generated loops are present in this chunk.

Runtime behavior appears only in consumers. DCE 12.0 files include this header together with `dce_12_0_offset.h`, then compose register operations through macros such as `FD(reg__field)` or `FN(reg, field)`. Those helpers pass the shift/mask constants from this header to read/modify/write helpers such as `generic_reg_update_soc15`, `generic_reg_set_soc15`, `get_reg_field_value`, and related register accessor wrappers.

## State And Data Effects

This chunk has no direct state effects: it allocates no data, mutates no memory, reads no hardware, and writes no hardware.

The constants indirectly define how consumer code interprets and programs hardware register state. Incorrect values in this chunk would affect:

- Performance monitor selection, counter enable/disable, interrupt acknowledge/status, and count-value extraction for visible `DC_PERFMON*` instances.
- PLL and pixel-clock programming fields, including frequency, calibration, loop, divider, reference-clock, output-clock, deep-color, double-rate, and resync controls.
- MCIF writeback buffer lifecycle state: buffer addresses, pitches, enabled/locked state, current line, buffer flip/submission status, overflow/error bits, watermarking, P-state behavior, QoS, self-refresh, and clock gating.
- CWB capture/writeback enablement, CRC masks/results, and fence parameters.
- Legacy VGA routing, memory aperture/page selection, mode controls, interrupt/status handling, and display-pipe VGA control.
- DCCG/reference/audio/deep-sleep clock controls and strap fields.

Because these are pre-shifted masks and shift positions, consumers typically rely on the invariant that `((value & MASK) >> SHIFT)` extracts a field and that write helpers clear `MASK` before inserting `(new_value << SHIFT) & MASK`.

## Dependencies

Primary dependencies visible from the repo:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h` provides the corresponding `mm<REGISTER>` offsets and `<REGISTER>_BASE_IDX` values. This chunk only supplies field-level bit layout.
- DCE 12.0 consumers include this header directly, including `display/dc/dce120/dce120_timing_generator.c`, `display/dc/hwss/dce120/dce120_hwseq.c`, `display/dc/irq/dce120/irq_service_dce120.c`, `display/dc/resource/dce120/dce120_resource.c`, `display/dc/gpio/dce120/hw_translate_dce120.c`, `display/dc/gpio/dce120/hw_factory_dce120.c`, and `amdgpu/gmc_v9_0.c`.
- Register helper macros in AMD display code depend on the naming convention. For example, `FD(reg__field)` expands to the `reg__field__SHIFT` and `reg__field_MASK` names defined here.
- SOC15 base segment definitions from `soc15_hw_ip.h` and ASIC-specific base offsets such as `vega10_ip_offset.h` are used with the offset header to build full register addresses; this mask header does not carry address information.

The file appears to be generated from ASIC register descriptions. Local correctness therefore depends on keeping this header synchronized with the DCE 12.0 offset header and with any generated register-list structs that expect these field names.

## Risks And Invariants

- The chunk boundary splits `DCE_VERSION`. Consumers that need `DCE_VERSION` masks require the next chunk as well; this chunk alone has only the shift macros for that register.
- Mask/shift pairing is the core invariant. A field with a correct shift but incorrect mask, or vice versa, can silently corrupt unrelated hardware bits during read/modify/write operations.
- Several status and acknowledge fields are adjacent in the same register, especially performance monitor and VGA interrupt/status registers. Mislabeling status versus ACK masks can cause stuck interrupts or unintended interrupt clearing.
- MCIF writeback fields include buffer address, offset, size, fence, lock, and status bits. Errors here can produce bad display writeback memory accesses, stale buffer flips, or incorrect synchronization with display/VCE paths.
- PLL, pixel-clock, deep-sleep, and clock-gating fields control hardware timing. Incorrect constants can cause display bring-up failures, unstable pixel clocks, or power-management regressions that are difficult to diagnose from software alone.
- The `PLL_MACRO_CNTL_RESERVED*` fields expose full-width masks. Although named reserved, consumers or debug tooling might still access them; changing these names or widths can break generated register dumps or low-level bring-up paths.
- The `L` suffix on masks makes these C long constants. Code and tooling should preserve the literal values exactly, especially for high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`.
- Macro namespace is global after inclusion. Duplicate names with other ASIC register headers are avoided by including only the intended ASIC-family mask header in each translation unit; mixing multiple incompatible mask headers can create redefinition or wrong-field hazards.

## Unresolved Cross-Chunk References

- `DCE_VERSION__MAJOR_VERSION_MASK` and `DCE_VERSION__MINOR_VERSION_MASK` are immediately after this range in chunk `chunk_24b66a9836fe_0002`.
- The include guard closing `#endif` is far later in the file, outside this chunk.
- Many sibling instances and later register blocks for DCE 12.0 are outside this range, so this chunk does not provide a complete per-file register inventory.
- The matching address definitions for all visible registers are in `dce_12_0_offset.h`; this chunk alone cannot map a field to an MMIO address.
- The generated source data or script that produced these masks is not visible in this chunk, so hardware-spec validation must compare against the generator output or ASIC register database.
- Actual read/write semantics, sequencing rules, and required delays for these fields live in consumer drivers and hardware documentation, not in this macro header.
