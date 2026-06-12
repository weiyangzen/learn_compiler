# Chunk Research: chunk_9984389b3beb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h`
Line range: 4536-5462

## Scope And Role

This chunk is the tail of an AMD SMU 7.0.1 generated register field mask/shift header. It contains only C preprocessor `#define` constants and the file-closing include guard `#endif`. There are no functions, structs, enums, executable statements, or local includes in this span.

The exported surface is a macro API for register bitfield consumers. Each field is normally represented by a pair:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Callers use these constants with register read/modify/write helpers elsewhere in the AMD DRM driver tree to isolate, compose, or test SMU register fields.

## Macro Families

The first visible section continues `CG_FREQ_TRAN_VOTING_0` from a prior chunk and then defines complete voting masks for `CG_FREQ_TRAN_VOTING_1` through `CG_FREQ_TRAN_VOTING_7`. These registers expose `*_FREQ_THROTTLING_VOTE_EN` bits for blocks such as `BIF`, `HDP`, `ROM`, `IH_SEM`, `PDMA`, `DRM`, `IDCT`, `ACP`, `SDMA`, `UVD`, `VCE`, `DC_AZ`, `SAM`, `AVP`, `GRBM_0` through `GRBM_15`, and `RLC`. The bit layout is repeated across voting registers: low bits cover named engines, bits `0xe` through `0x1d` cover GRBM instances, and bit `0x1e` covers RLC. `CG_FREQ_TRAN_VOTING_0` is incomplete in this chunk because its earlier fields precede line 4536.

Clock, display, ACPI, and deep-sleep controls follow:

- `PLL_TEST_CNTL` defines source/reference selector fields, reference test count, reset, and test count fields.
- `CG_STATIC_SCREEN_PARAMETER`, `CG_DISPLAY_GAP_CNTL`, and `CG_DISPLAY_GAP_CNTL2` define static-screen thresholds, vertical blank interval timer fields, display gap fields, memory-change display gap fields, and a full-width VBI prediction field.
- `CG_ACPI_CNTL` defines SCLK ACPI divider and SCLK-change skip bits.
- `SCLK_DEEP_SLEEP_CNTL`, `SCLK_DEEP_SLEEP_CNTL2`, `SCLK_DEEP_SLEEP_CNTL3`, and `SCLK_DEEP_SLEEP_MISC_CNTL` define SCLK deep-sleep dividers, hysteresis, ramp disable, enable bit, shallow divider, in/out cushion, DPM/OCP divider fields, and many busy/allow mask bits for BIF, UVD, MC, SMU, VCE, AZ, RLC, HDP, ROM, interrupt/semaphore, DMA, SDMA, SAM, and GRBM instances.
- `LCLK_DEEP_SLEEP_CNTL` and `LCLK_DEEP_SLEEP_CNTL2` mirror the deep-sleep pattern for LCLK, including divider, ramp disable, hysteresis, enable, reserved regions, PCIe/L1/L2 idle signals, wake signals, DMA activity, SMU busy, SCLK running, and RLC graphics-clock-off masking.

Power-management profile and low-power threshold fields appear next:

- `TARGET_AND_CURRENT_PROFILE_INDEX_1` packs current and target indices for `VDDCI`, `MVDD`, `VDDC`, and PCIe into four-bit nibbles across the 32-bit register.
- `CG_ULV_PARAMETER` defines ultra-low-voltage threshold and threshold unit.
- `SCLK_MIN_DIV` defines fractional and integer divider components.

The `LCAC_*` family defines low-current/activity counter configuration and override fields for `SX0`, `MC0` through `MC3`, and `CPL`. Each `*_CNTL` register has enable, threshold, block-id, and signal-id fields. Each `*_OVR_SEL` and `*_OVR_VAL` register is a full 32-bit override selector/value.

The ROM-facing macro families define SMC indirect ROM access, ROM control/status, page mirroring, clock gating, indexed ROM access, and software command/data windows:

- `ROM_SMC_IND_INDEX` and `ROM_SMC_IND_DATA` expose full-width SMC indirect address/data fields.
- `ROM_CNTL` covers SCK overwrite, ROM clock gating enable, chip-select-to-SCK timing, and SCK prescalers for reference and crystal clocks.
- `PAGE_MIRROR_CNTL` covers page mirror base address, invalidate, enable, and usage.
- `ROM_STATUS` exposes the `ROM_BUSY` bit.
- `CGTT_ROM_CLK_CTRL0` defines on-delay, off-hysteresis, and two soft override bits.
- `ROM_INDEX`, `ROM_DATA`, and `ROM_START` expose indexed ROM access and start address fields.
- `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64` define the software ROM command window, including data size, command size, return-data enable, done status, instruction/address packing, and 64 full-width data registers.

The final visible status/control macros are `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK`, `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK`, and `SMC_SYSCON_MISC_CNTL__pre_fetcher_en_*`. The file closes with `#endif /* SMU_7_0_1_SH_MASK_H */`, so this chunk includes the end of the header.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time structure visible here is the terminating include guard. All behavior is indirect: downstream C code includes this header, then uses the constants in arithmetic or bitwise expressions for MMIO register access.

## State Model

The state represented here is hardware register state, not C-owned memory. The macros describe bit positions and masks in SMU-related registers:

- Frequency throttling vote-enable bits select which hardware blocks can vote on frequency transitions.
- Deep-sleep control fields gate entry/exit behavior based on divider settings, hysteresis, enable bits, and masked busy/idle inputs.
- Profile index fields expose current and target power/voltage/PCIe profile indices.
- LCAC fields select hardware activity signals and thresholds and can override selected values.
- ROM fields represent indirect/indexed/software command state for ROM access and ROM clock/page-mirror control.

Because the header contains constants only, it does not enforce sequencing, locking, polling, or hardware readiness. Those rules must come from the register programming code that includes the header and from adjacent register offset definitions.

## Dependencies

Direct dependencies in this chunk are limited to the C preprocessor and the surrounding include guard opened earlier in the file. Practical dependencies are external:

- Register address definitions, likely from the sibling `smu_7_0_1_d.h` or related ASIC register headers.
- AMD DRM/SMU register access helpers that apply `MASK`/`SHIFT` pairs to MMIO values.
- Hardware documentation or generated register databases that define the authoritative bit layout.
- Earlier chunks of this same file for the file prologue, include guard start, and earlier fields such as the beginning of `CG_FREQ_TRAN_VOTING_0`.

## Risks And Edge Cases

- The repeated `MASK`/`SHIFT` naming contract is easy for consumers to rely on mechanically. A typo in a generated macro name or bit value would compile cleanly but program the wrong hardware field.
- Several field names end in `_MASK_MASK`, for example `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`. This is intentional-looking generated naming where the hardware field itself contains `MASK`; consumers must not simplify these names by hand.
- Reserved fields are exposed for `LCLK_DEEP_SLEEP_CNTL` and `LCLK_DEEP_SLEEP_CNTL2`. Driver code should preserve reserved bits unless hardware documentation explicitly permits writes.
- Full-width masks such as `0xffffffff` require care with signed integer promotion in C expressions. Callers should use unsigned register types when shifting or composing values.
- `CG_FREQ_TRAN_VOTING_0` is only partially visible in this chunk, and `CG_FREQ_TRAN_VOTING_1` through `7` are highly repetitive. Any generated merge or audit should compare the full family across chunk boundaries before drawing conclusions about completeness.
- The file ends immediately after `SMC_SYSCON_MISC_CNTL__pre_fetcher_en__SHIFT`; if later tooling appends definitions to generated headers, it must move the include-guard close accordingly.

## Unresolved Cross-Chunk References

- The header prologue, include guard opening, license/banner, and any includes are outside this line range.
- The beginning of `CG_FREQ_TRAN_VOTING_0` is in the previous chunk. This chunk starts at `GRBM_10`, so bits for lower engines and `GRBM_0` through `GRBM_9` are not visible here.
- Register offset definitions for every macro family are outside this chunk and probably live in a companion generated header.
- Actual users of these macros are outside this chunk. This report cannot determine which fields are read-only, write-only, read/modify/write, or timing-sensitive without inspecting driver call sites and hardware docs.
