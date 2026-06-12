# Chunk Research: chunk_4c98275fbea6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`  
Line range: 15211-21530

## Scope

This chunk is a generated-style C header fragment for Vega10 GPU register, packet, shader ISA, and performance-counter values. It contains no executable functions, callbacks, structs, or data storage definitions. Its API surface is the set of exported preprocessor constants and `typedef enum` types that downstream AMDGPU code can include when programming registers, decoding command packets, constructing shader instruction fields, or selecting hardware performance counters.

The chunk starts after earlier SQ address-window constants and begins with SQ decoder range macros. It ends in the middle of `RMIPerfSel`; the enum is opened inside this chunk and closed later, beyond the requested range.

## API Surface

The visible API consists of numeric ABI constants:

- SQ macro constants for decoder address ranges, dispatcher limits, program SGPR/VGPR limits, exception bit encodings, hardware-inserted instruction IDs, wait-count field partitions, EDC FUE selectors, instruction encoding masks/fields, opcode values, special source encodings, hardware register IDs, DPP/SDWA controls, message IDs, and scalar/vector/data-share/memory/image opcodes.
- `CSDATA_TYPE` plus width macros for command/status data fields.
- VGT draw, primitive, tessellation, geometry-shader, cache-invalid, distribution, shader-stage, event, and performance-counter enums, including `VGT_EVENT_TYPE`, `VGT_PERFCOUNT_SELECT`, `IA_PERFCOUNT_SELECT`, `WD_PERFCOUNT_SELECT`, and WD draw metadata enums.
- GB and TP/TCP/TCC/TCA enums for tiling table sizes, texture address modes, texture/cache performance selections, cache policy controls, watch modes, data-select/memory injection selectors, and cache-client performance selections.
- GRBM and per-shader-engine GRBM performance selector enums for global and SE-local busy or clean state reporting.
- CP enums for ring, pipe, ME identifiers, stream and CP perfmon state, perfmon enable policy, CPG/CPF/CPC performance selections, tag RAM selection, semaphore/IQ response macros, VMID width, and config/uconfig/context register-space bounds.
- SX and DB enums for blending optimization, render-target downconversion, shader export performance selections, depth/stencil/z behavior, DB performance selections, ring counter selection, memory arbitration watermarks, DFSM flush events, and pixel-pipe counters.
- TA/TEX/VTX/TVX enums for sampler border color, chroma key, clamp and filter modes, texture dimensions, format component interpretation, anisotropy, request size, vertex fetch behavior, texture/vertex data formats, swizzles, endian mode, texture instruction classes, resource validity, and numeric formats.
- PA/SU/SC enums for primitive assembly and raster performance counters, raster configuration maps/selectors, binning controls, and coverage-to-shader selection.
- `RMIPerfSel` starts at line 21419 and visible entries cover RMI busy/clock/window events, ATC invalidation per VMID, UTCL1 miss/stall/fifo events, RB/RMI write and read request/return traffic, RMI/TC request traffic, XNACK/PRT/skid/reorder FIFO events, probe path handshake events, and early write ACK events through line 21530.

The chunk also intentionally repeats generic macro names such as `SQ_F`, `SQ_LT`, `SQ_EQ`, `SQ_LE`, `SQ_GT`, and `SQ_GE` under both integer and floating comparison value sections with identical numeric values. These are preprocessor definitions, not enum-scoped names.

## Control Flow

There is no runtime control flow in this range. The only ordering semantics are compile-time declaration order and numeric ordering of enum members and macros. Several value groups encode hardware state transitions or command operations, for example perfmon states `DISABLE_AND_RESET`, `START_COUNTING`, and `STOP_COUNTING`, VGT/DB flush event codes, and shader opcodes for branches, waits, memory operations, atomics, messages, and image sampling. Actual sequencing is implemented by code that writes registers or emits packets elsewhere; this header only names the numeric fields.

## State And Data Model

The state represented here is hardware-visible state rather than in-memory software state:

- Register-space bounds split config, persistent, context, and uconfig address ranges.
- Opcode, instruction-encoding, and source/destination macros define stable bit patterns consumed by shader assemblers, disassemblers, or command builders.
- Performance-counter enums map selector fields to hardware event sources across VGT, IA, WD, TA, TD, TCP, TCC, TCA, GRBM, CP, SX, DB, SU, SC, and RMI blocks.
- Cache, memory, texture, raster, depth/stencil, and binning enums represent register field values written into GPU block configuration registers.

No mutable variables, initialization routines, or ownership rules are present. The stability requirement is ABI-level: numeric values must match Vega10 hardware documentation and the register headers used by the rest of the AMDGPU driver.

## Dependencies

This chunk has no local `#include` dependency and introduces no dependency on functions or types outside the header beyond ordinary C enum/preprocessor syntax and the surrounding include guard from earlier/later chunks. Its meaningful dependencies are external and implicit:

- Hardware register definitions and bitfield macros elsewhere in the AMDGPU source tree consume these constants as field values.
- Packet emission, shader debug, perf counter, and register programming code must use the exact numeric values defined here.
- The enclosing `vega10_enum.h` include guard and earlier enum sections are outside this chunk; downstream consumers see this chunk only as part of the full header.

## Risks

- Numeric drift is the main risk. Any changed value can silently program the wrong hardware selector, opcode, register-space range, or packet field.
- Preprocessor macros are globally scoped. Repeated generic names like `SQ_F` and `SQ_LT` can collide with other included headers or make section-local intent unclear, even when the values happen to match.
- Some enum names are broad, for example `ForceControl`, `ZOrder`, `StencilOp`, and `PerfCounter_Vals`; these names can conflict with other unprefixed C identifiers in large include graphs.
- This file appears generated or imported from hardware XML/spec data. Manual edits are high risk because many sections have dense sequential values and reserved holes.
- The chunk ends mid-`RMIPerfSel`, so any parser, merger, or generated report treating this range as a standalone valid C fragment will see an unterminated enum.
- Spelling anomalies are preserved as ABI names, such as `DB_PEFF_SEL_prezl_tile_mem_stall`; correcting them would break consumers that reference the current symbol.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the full header, include guard, earlier enum definitions, and SQ address-window constants immediately before this range. This chunk depends on that context for a syntactically complete header.
- `RMIPerfSel` continues after line 21530 and closes at line 21652 in the next chunk; entries from `RMI_PERF_SEL_RMI_RB_32BRDRET_VALID_CID7` onward are only partially visible here.
- The next chunk also begins the `IH_PERF_SEL` section after the RMI enum closes. Any whole-file report should connect this chunk's RMI section with the later IH/SEM/SDMA sections.
- Uses of these constants are not visible in this chunk. The consumers likely live in Vega10 register programming, performance-monitoring, shader debug, packet emission, or generated register-header companion files elsewhere in `drivers/gpu/drm/amd`.
