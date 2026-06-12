# Chunk Research: chunk_96d963503f1a_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 57298-59790

## Scope And Role

This chunk is part of a generated AMD DCN 4.2.0 ASIC register shift/mask header. It contains C preprocessor constants for hardware register fields, not executable code. The constants define bit positions (`__SHIFT`) and masks (`_MASK`) used by AMDGPU/DCN register helpers to compose, update, and decode 32-bit register values.

The range spans display color-pipeline register surfaces in the MPC area: MPCC OGAM instance 2 tail fields, complete MPCC OGAM instance 3 fields, MPC output color-space conversion/denormalization fields, RMCM instance 0 and most of RMCM instance 1 shaper/3D LUT/gamut-remap fields, and the beginning of DC performance monitor 22 counter-control fields. It starts inside an `MPCC_OGAM2` region register and ends inside `DC_PERFMON22_PERFCOUNTER_STATE`, so both boundaries require adjacent chunks for complete register definitions.

## APIs And Entry Points

- `MPCC_OGAM2_*` macros cover the tail of OGAM2 RAM A region definitions, full RAM B start/end/offset/region definitions, and OGAM2 gamut-remap coefficient format, mode, and matrix coefficient registers.
- `MPCC_OGAM3_*` macros define OGAM3 control, LUT index/data/control, RAM A and RAM B start/end/offset/region descriptors, and gamut-remap format/mode/matrix coefficients.
- `MPC_OUT0_*` through `MPC_OUT3_*` macros define MPC output mux selection, denormalization control, G/Y and B/CB clamps, CSC mode, and two-bank CSC coefficient registers for four output pipes.
- `MPC_OUT_CSC_COEF_FORMAT` defines global output CSC coefficient format fields. `MPC_OCSC_TEST_DEBUG_INDEX` and `MPC_OCSC_TEST_DEBUG_DATA` expose output CSC debug-register index/data access fields.
- `MPC_RMCM0_*` macros cover RMCM0 shaper control, shaper scale/offset, shaper LUT index/data/write-enable, shaper RAM A/B region programming, 3D LUT mode/index/data/read-write control, 3D LUT output normalization/offset/scale, gamut-remap format/mode/matrix, memory power control, fast-load select/status, RMCM control, and test debug index/data.
- `MPC_RMCM1_*` macros mirror RMCM1 shaper, 3D LUT, gamut-remap, memory power, fast-load, and control fields, but this chunk does not include RMCM1 test-debug macros if those exist elsewhere.
- `DC_PERFMON22_*` macros begin the DC performance monitor 22 API with performance counter control, counter control 2, and a partial counter-state register.

These macros are consumed as compile-time API names by register access code elsewhere. A caller typically masks a value with a `_MASK` constant and shifts it using the matching `__SHIFT` constant; this file does not provide accessor functions.

## Control Flow

There is no runtime control flow in this chunk. The effective structure is generated and declarative:

- Comment lines identify register names and `addressBlock` boundaries.
- Each register has one or more `#define` entries for field shifts followed by matching field masks.
- Repeated color blocks use stable patterns: RAM region registers encode two neighboring regions per 32-bit register, color matrix registers encode two 16-bit coefficients per register, and per-output CSC blocks repeat for outputs 0 through 3.
- OGAM and RMCM LUT blocks define index/data/control fields that are expected to be driven by external programming sequences, but no sequencing is encoded here.
- DC perfmon fields expose counter selection, count modes, run/stop control, interrupt enable/mask/status, and per-counter state selectors; actual polling, interrupts, and start/stop behavior are implemented by code outside this header.

## State And Invariants

- No C objects, functions, mutable variables, or runtime state are declared here. Hardware state is represented only by symbolic bit fields for MMIO registers.
- Every complete field in the range should have a shift/mask pair. Consumers rely on masks matching shifts and field widths exactly.
- Most register values are 32-bit fields with `L`-suffixed integer constants. Single-bit fields use one-bit masks; packed fields commonly use masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, `0x70000000L`, `0x0000FFFFL`, and `0xFFFF0000L`.
- OGAM RAM region registers pack an even region in low bits and the following odd region in high bits. Region LUT offsets occupy 9-bit fields; number-of-segment fields occupy 3-bit fields.
- Start/end/base/slope/offset controls are per color channel (`B`, `G`, `R`) and duplicated for RAM A and RAM B. The same pattern appears for MPCC OGAM and RMCM shaper RAMs, though RMCM shaper end controls use a combined end/end-base layout.
- Gamut-remap and CSC matrix registers expose two coefficient banks (`A` and `B`) and pack coefficient pairs such as `C11/C12`, `C13/C14`, `C21/C22`, `C23/C24`, `C31/C32`, and `C33/C34`.
- RMCM memory power fields distinguish shaper memory and 3D LUT memory force/disable/low-power/state bits. Fast-load status distinguishes done, soft underflow, and hard underflow bits.
- `DC_PERFMON22_PERFCOUNTER_STATE` encodes state and state-select fields for counters 0 through 7, but this chunk includes only the shifts and masks through `PERFCOUNTER_STATE_SEL3_MASK`; remaining masks are beyond the line range.

## Dependencies

- This header depends on companion generated DCN 4.2.0 register address headers for the actual register offsets and address blocks. This chunk supplies shifts and masks only.
- Consumers are AMDGPU/DCN display code that programs MPC/MPCC/RMCM color processing, LUTs, gamut remap, output CSC, denormalization, and performance monitoring.
- Semantic correctness depends on AMD DCN hardware register documentation or generator metadata for access type, reset values, write-one-to-clear behavior, and legal enumerations. None of those properties are represented by these macros.
- The `addressBlock` comments tie the macros to generated blocks including `dce_dc_mpc_mpcc_ogam3_dispdec`, `dce_dc_mpc_mpc_ocsc_dispdec`, `dce_dc_mpc_mpc_rmcm0_dispdec`, `dce_dc_mpc_mpc_rmcm1_dispdec`, and `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`.
- The macros rely only on the C preprocessor and integer constants. There are no local includes, types, inline helpers, or function declarations in this span.

## Risks And Edge Cases

- The chunk starts with the final two masks for `MPCC_OGAM2_MPCC_OGAM_RAMA_REGION_10_11`; the shifts and lower masks for that register are in the previous chunk. Treating this range as a complete OGAM2 register block would miss earlier RAM A control and region fields.
- The chunk ends before completing `DC_PERFMON22_PERFCOUNTER_STATE`; masks for counters 4 through 7 and later perfmon control/value registers continue after line 59790.
- The macro names are long and highly repetitive. Copying an `MPCC_OGAM2`, `MPCC_OGAM3`, `MPC_RMCM0`, or `MPC_RMCM1` name into the wrong instance can compile but program the wrong hardware block.
- The generated constants use signed `long` suffixes. Kernel register code normally handles these as unsigned register-width values, but ad hoc signed arithmetic around masks such as `0xFFFF0000L`, `0xFFFFFFFCL`, or `0xE0000000L` can be brittle.
- LUT and fast-load fields expose control/status surfaces but do not encode required programming order, synchronization, or polling rules. Misordered writes could corrupt color state or observe underflow/status bits incorrectly.
- Perfmon interrupt/status fields are only named bit positions. Whether a bit is read-only, write-one-to-clear, sticky, or level-triggered must be determined outside this chunk.
- Repeated register layouts make generator or transcription errors hard to spot by local inspection; the field patterns look intentionally regular across instances and outputs.

## Unresolved Cross-Chunk References

- Register address macros, base-address selection, indirect register access rules, and higher-level `REG_SET`/`REG_GET` helpers are outside this chunk.
- The complete beginning of the `MPCC_OGAM2` block, including earlier control, LUT, RAM A start/end/offset, and `RAMA_REGION_10_11` shift definitions, is in the previous chunk.
- The remainder of `DC_PERFMON22_PERFCOUNTER_STATE` and subsequent `DC_PERFMON22_PERFMON_*` value/control/interrupt registers are in the next chunk.
- Driver functions that program output gamma, shaper LUTs, 3D LUTs, gamut remap, output CSC, denormalization, memory power, fast loading, and perfmon counters are outside this generated header range.
- Legal field values and hardware sequencing requirements for mode fields, matrix coefficient formats, LUT index/data writes, memory power state transitions, and perfmon counter selection are not resolved here.
