# Chunk Research: chunk_5eab88da3ae1_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 2407-4822

## Scope

This chunk is a generated-style AMD GC 9.2.1 register bitfield header segment. It exports C preprocessor constants only: `*_SHIFT` values and `*_MASK` bit masks for fields inside shader, texture, GDS, DB/RB, GB, and related graphics-core registers. There are no functions, structs, enums, includes, runtime branches, or executable statements in this range.

The visible API consists of 2178 `#define` lines. Field groups are introduced by `//REGISTER_NAME` comments, with address-block comments splitting the later part of the chunk into `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`.

## API Surface

The exported macro pattern is:

- `REGISTER__FIELD__SHIFT`: bit position for a hardware register field.
- `REGISTER__FIELD_MASK`: unshifted mask for that field in a 32-bit register word.

Major visible register families:

- Lines 2407-2418: tail of `SQC_DSM_CNTL2B`, covering ECC/error-injection masks for instruction/data RAMs and FIFOs.
- Lines 2419-2467: SQ timestamp, indirect-index/data, command, and time registers (`SQ_REG_TIMESTAMP`, `SQ_CMD_TIMESTAMP`, `SQ_IND_INDEX`, `SQ_IND_DATA`, `SQ_CMD`, `SQ_TIME_HI`, `SQ_TIME_LO`).
- Lines 2468-2929: SQ instruction encoding field layouts for DS, EXP, FLAT, GLBL, MIMG, MTBUF, MUBUF, SCRATCH, SMEM, SOP, VINTRP, VOP, VOP3, DPP, and SDWA forms. These macros describe operands, opcodes, encoding fields, modifiers, register indexes, and write masks for instruction decoding or debug formatting.
- Lines 2930-2977: SQ load-balancer counter controls and per-CU counter data registers.
- Lines 2978-3176: SQ thread-trace word formats for common, event, instruction, PC, userdata, issue, misc, perf, register, timestamp, wave, and wave-start records.
- Lines 3177-3395: SQ wave execution and resource descriptor fields, including `EXEC_HI/LO`, buffer resource words, image resource words, sampler words, flat scratch words, and `M0` GPR index state.
- Lines 3396-3535: SQC instruction/data cache UTCL1 control and status registers, with retry, fault, ATC, ordering, XNACK, probe, and status fields.
- Lines 3536-3928: `gc_shsdec` graphics shader front-end fields: `SX_DEBUG_1`, SPI phase/control/debug-busy masks, CU enable/static CU masks, wavefront lifetime limits/status, load-balancer data, GDS credits, SX export/scoreboard buffer sizing, CSQ wave activity, per-CU wave data, and trap-screen base/mask/GPR-min registers.
- Lines 3929-4097: `gc_tpdec` texture pipe fields: `TD_CNTL`, `TD_STATUS`, TD DSM controls, TD scratch, `TA_CNTL`, `TA_CNTL_AUX`, reserved/status/scratch fields. These cover texture address/data behavior, debug controls, cache policy, filter/border behavior, and fault/status bits.
- Lines 4098-4236: `gc_gdsdec` global data share fields: `GDS_CONFIG`, `GDS_CNTL_STATUS`, enhancement/protection-fault fields, VM protection fault reporting, DSM controls, and watchdog/control-sideband fields.
- Lines 4237-4822: `gc_rbdec` render-backend and graphics-banking fields: DB debug/configuration registers, DB credit/watermark/subtile/free-cacheline/FIFO/exception/ring/RMI/DFSM controls, CC RB redundancy/backend-disable/daisy-chain fields, `GB_ADDR_CONFIG` and readback fields, backend map/GPU ID fields, and `GB_TILE_MODE0` through `GB_TILE_MODE10` tiling layout masks.

## Control Flow

There is no local control flow. The file segment is declarative data for the preprocessor.

The effective data flow is macro expansion in external AMDGPU code. Consumers combine these `*_SHIFT` and `*_MASK` constants with register values from companion offset headers, register read/write helpers, packet emitters, debug tooling, or generated decode code. In this chunk, ordering matters mainly for human and script parsing: a `//REGISTER` comment is followed by a contiguous set of field definitions for that register, and later address-block comments group registers by hardware block.

## State Represented

The macros describe hardware-visible bitfields rather than driver-owned state:

- SQ command/debug state: indirect register access fields, wave/SIMD/thread targeting, command VMID checks, timestamps, and time values.
- Instruction word state: packed instruction encodings and operand fields for scalar, vector, memory, image, scratch, interpolation, DPP, and SDWA instruction forms.
- Trace/perf/debug state: SQ load-balancer counters, thread-trace record formats, SPI debug-busy subfields, wave lifetime limits/status, CSQ active status/counts, SQC UTCL1 status, and DB/TA/GDS debug fields.
- Descriptor state: buffer, image, sampler, flat-scratch, and GPR-index descriptor layouts used by shader execution.
- Cache and memory-management state: SQC ICACHE/DCACHE UTCL1 controls, retry/fault behavior, GDS protection faults, texture address cache policy fields, and DB RMI cache policy.
- Graphics pipeline state: SPI wave/control and trap-screen state, TA/TD texture pipe control/status, GDS configuration, DB render-backend controls, CC RB backend mapping/redundancy, GB address configuration, and tile-mode descriptors.

## Dependencies

This chunk has no explicit include dependencies, but its macro API is conventionally coupled to:

- `gc_9_2_1_offset.h`, which provides register offset macros for the register names whose fields are defined here.
- AMDGPU register access helpers that expect mask and shift macros to be named exactly as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Generated hardware register databases or scripts that produce these headers; consumers should treat the literal constants as authoritative rather than recalculating masks from names.
- Adjacent sections of this same header for complete register-family coverage. The first visible lines are the end of a prior `SQC_DSM_CNTL2B` field group, and the final visible lines stop after `GB_TILE_MODE10`.

## Risks

- Boundary incompleteness: lines 2407-2418 are only the mask tail of `SQC_DSM_CNTL2B`; the matching shift definitions and earlier fields are outside this chunk.
- Mask/shift pairing is implicit by name. Parser or refactor tooling must pair `REGISTER__FIELD__SHIFT` with `REGISTER__FIELD_MASK` and must not assume every pair appears adjacent at chunk boundaries.
- These are 32-bit hardware bit layouts encoded as `L`-suffixed integer constants. Changing literal width, signedness assumptions, or suffix formatting can affect builds or static checks in consumers.
- Several register groups have repeated patterns with numeric suffixes, such as `GB_TILE_MODE0` through `GB_TILE_MODE10` and `SPI_WF_LIFETIME_STATUS_0` through `_20`. Scripts should preserve explicit names and not infer missing or future registers.
- Debug and fault-control fields have hardware side effects when used by external code. A wrong mask or shift could target unrelated bits in SQ/SQC/SPI/TA/GDS/DB/GB registers.
- Address-block comments appear only starting at line 3536 in this chunk. Earlier SQ/SQC groups are still in the same generated header but lack a visible address-block marker in the requested range.

## Unresolved Cross-Chunk References

- The complete `SQC_DSM_CNTL2B` definition begins before line 2407; adjacent previous lines are required for the shift definitions and full field set.
- `GB_TILE_MODE` definitions likely continue after line 4822 with additional numbered modes or related GB macro groups; following chunks are needed for the rest of the render-backend/tile-mode section.
- Exact register offsets, base indices, and address-block bases are not defined in this mask header segment and must be resolved from the companion `gc_9_2_1_offset.h` and nearby generated comments.
- Legal programming sequences, reset values, read/write permissions, and side effects are not visible here. They require hardware documentation or the driver code that uses these macros.
- External call sites are outside this chunk, so the report cannot identify which masks are used for initialization, debug dumps, tracing, RAS handling, or command emission without cross-file research.
