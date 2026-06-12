# Chunk Research: chunk_a607f6eee327_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 49121-51594

## Scope

This chunk is a data-only slice of the generated DCN 3.1.4 shift/mask register header for AMD display hardware. It defines C preprocessor constants for bitfield shifts and masks, not executable code. The visible range starts in the middle of `DSCC0_DSCC_PPS_CONFIG15` with three mask macros for DSC range QP/BPG fields, continues through repeated DSC compressor instances and performance monitor blocks, then enters display writeback (`DWB`) top/control/gamut/output-gamma definitions. It ends in the middle of `DWB_OGAM_RAMA_REGION_30_31`, after two shift macros and before the matching region 30/31 mask macros.

The requested range contains 2,135 `#define` lines: 1,067 `__SHIFT` definitions and 1,068 `_MASK` definitions. There are no functions, structs, enums, inline helpers, or include directives in this slice.

## APIs And Data Defined

The public API surface is the generated macro namespace used by AMD display register access code. Each field has a pair shaped like:

- `<REGISTER>__<FIELD>__SHIFT`, containing the bit offset within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`, containing the bit mask for the same field.

The major visible register families are:

- Tail of `DSCC0` DSC compressor packet-parameter-set (`PPS`) and status fields: range min/max QP and BPG offsets for PPS config 15-22, memory low-power controls, squared error counters, max absolute error counters, rate buffer fullness fields, rate-control buffer fullness fields, and debug bus rotate fields.
- `DC_PERFMON17` through `DC_PERFMON20`, paired with DSC instances 0-3. Each block exposes a repeated performance counter layout: `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, low/high counter readback fields, and read select fields.
- Complete visible `DSC_TOP1/2/3`, `DSCCIF1/2/3`, and `DSCC1/2/3` mask blocks. These include top-level DSC clock/debug controls, DSCC input format and dimensions, DSCC slice/config/status/interrupt fields, PPS config 0-22 fields, memory power control, error metrics, rate buffers, and debug bus rotation.
- `DWB` top/writeback block fields beginning at `DWB_ENABLE_CLK_CTRL`, including DWB clock enable/gating, memory power controls, frame-capture mode, capture window/source geometry, update lock/pending state, CRC controls and values, output format/range fields, MMHUBBUB backpressure counters, host read throttle, overflow status/counters, soft reset, and debug select.
- `DC_PERFMON21`, the writeback-associated performance monitor block, with the same counter/control/state/readback shape as the DSC perfmon blocks.
- `DWB` color processing fields under `dwbcp`: HDR multiplier, gamut-remap mode/coefficient format, gamut-remap matrices A and B, output gamma (`OGAM`) control, LUT index/data/control, RAM A start/end/base/slope/offset fields per RGB channel, and RAM A region descriptors for region pairs 0-1 through the first two fields of 30-31.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register-table macros and MMIO helpers elsewhere in the AMD display driver.

The implied consuming flow is:

1. A DCN 3.1.4 implementation includes this `*_sh_mask.h` header together with the matching generated offset header.
2. Register-list or field-update macros paste symbolic register and field names into the `__SHIFT` and `_MASK` macro names.
3. Generic read/modify/write helpers use the mask to clear or isolate a field and the shift to position the caller-provided value.
4. Hardware state changes occur only in the external caller that writes the corresponding register.

This chunk therefore affects control flow indirectly. Wrong masks or shifts can make otherwise-correct C code program the wrong bits for DSC setup, performance monitoring, writeback capture, CRC, overflow handling, gamut remap, or output gamma.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants describe mutable hardware state owned by external display code.

Visible hardware state includes:

- DSC compressor state for instances 0-3: PPS rate-control parameters, slice counts, RC model/buffer parameters, initial/final offsets, line BPG offsets, flatness and quantization limits, memory power policy/state, error metrics, and interrupt status/ack/mask bits.
- Perfmon state for DSC and writeback blocks: event selection, counted value type, increment/run/stop modes, counter state selection, report count, count-off interrupt status/ack, current value high/low readback, and counter interrupt status/ack bits.
- Writeback state: enable and clock-gating bits, output FIFO and OGAM LUT memory power state, frame capture enable/rate/window/source geometry, update lock/pending state, CRC masks and signatures, output format/denorm/min/max, host read rate, overflow flags/acks/interrupt controls, and soft reset/debug bits.
- Writeback color-processing state: HDR multiplier, two gamut-remap matrices, OGAM LUT indexing/data access, ROM/LUT mode and RAM select, RAM A start/end/base/slope/offset values, and region-pair LUT offset/segment counts.

## Dependencies

- This header depends on the matching DCN 3.1.4 register-offset header for register addresses. The macros here only describe field positions within registers.
- Consumers depend on the generated naming convention exactly: `<block/register>__<field>__SHIFT` and `<block/register>__<field>_MASK`. Token-pasting register helpers will fail to compile if names are changed even when values are unchanged.
- Register write helpers in AMD display code are expected to combine these masks and shifts with raw register values, usually through generated register lists and generic `REG_GET`, `REG_SET`, or update-style macros.
- Field meanings also depend on the hardware register specification used to generate this file. The chunk does not contain value enumerations for fields such as pixel format, memory power state, perfmon event selection, debug selection, or output format.
- The repeated DSC/perfmon instance numbering depends on adjacent offset/base definitions and on external code deciding which hardware instance is active for a stream or writeback path.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can silently alter adjacent hardware fields during read/modify/write operations.
- The chunk starts mid-register: `DSCC0_DSCC_PPS_CONFIG15__RANGE_MIN_QP0_MASK`, `RANGE_MAX_QP0_MASK`, and `RANGE_BPG_OFFSET0_MASK` are present, but their shifts and the preceding `RC_BUF_THRESH12/13` fields are outside the requested line range.
- The chunk ends mid-register: `DWB_OGAM_RAMA_REGION_30_31__DWB_OGAM_RAMA_EXP_REGION30_LUT_OFFSET__SHIFT` and `...REGION30_NUM_SEGMENTS__SHIFT` are visible, but the region 31 shifts and all masks for `DWB_OGAM_RAMA_REGION_30_31` are outside this chunk.
- Repeated DSC instances must remain instance-consistent. `DSCC1`, `DSCC2`, and `DSCC3` have highly regular copies of PPS/config/status/error/rate/debug fields; copy/paste or generator drift in one instance would compile but target wrong semantics for that instance.
- Perfmon blocks `DC_PERFMON17` through `DC_PERFMON21` repeat the same field layout under different prefixes. Consumers may rely on this regularity when building per-instance perfmon tables.
- Some masks use nearly all bits of a 32-bit word, including `0xFFFFFFFFL` for low counter/error values and high-bit fields such as interrupt ack/status masks. Signedness assumptions in consumers must treat these as unsigned bit masks, not signed arithmetic values.
- Several fields have duplicated words in their generated names, such as `PERFCOUNTER_OFF_MASK_MASK` and `DWB_OVERFLOW_STATUS__DWB_DATA_OVERFLOW_MASK_MASK`. These are intentional field-name plus suffix constructs and should not be simplified manually.
- There are no local type checks. Invalid values wider than the mask are the responsibility of external setter macros or callers.

## Unresolved Cross-Chunk References

- Lines before 49121 contain the opening of this header, include guard, prior register blocks, and the missing shift/mask context for the beginning of `DSCC0_DSCC_PPS_CONFIG15`.
- Lines after 51594 contain the rest of `DWB_OGAM_RAMA_REGION_30_31`, later RAM A/RAM B OGAM region definitions, subsequent DWB or DCN register blocks, and the closing guard.
- The matching `dcn_3_1_4_offset.h` file is required to map these field definitions to actual MMIO addresses.
- The generated source database or hardware spec that defines legal values for fields is not visible here.
- External AMD display implementation files decide when these fields are read or written, which values are legal for a given ASIC/display mode, and how DSC, perfmon, writeback, gamut remap, and OGAM state transitions are sequenced.
