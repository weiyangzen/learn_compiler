# Chunk Research: chunk_ec2715c8d798_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`  
Line range: 9363-14182

## Scope

This chunk is a generated AMD GFX 7.2 shader/register bitfield header slice. It contains only C preprocessor constants of the form `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`; there are no functions, structs, enums, inline helpers, control statements, or storage definitions in this range.

The range begins inside the `CGTS_CU0_LDS_SQ_CTRL_REG` field list, after its `LDS_MASK` and `LDS__SHIFT` definitions from the previous chunk. It then covers compute-unit clock-gating/test registers, SPI shader dispatch/programming registers, SQ/SQC configuration and debug registers, SX/TCC/TCA/TCS/TA/TD/TCP blocks, and ends at the first field of `TC_CFG_L1_LOAD_POLICY0`. Register address macros such as `mmCGTS_CU0_LDS_SQ_CTRL_REG` are not defined here; consumers pair this file with `gfx_7_2_d.h` or, in some CIK paths, `gfx_7_0_d.h`.

## APIs And Constants

The public surface is the macro namespace exported by the header:

- `CGTS_CU*_...` constants for CU0-CU15 clock/test controls, including SP0/SP1, LDS/SQ, TA/SQC or TA-only, and TD/TCP fields. The common low half uses unit fields like `SP00`, `LDS`, `TA`, or `TD`; the upper half uses paired fields like `SP01`, `SQ`, `SQC`, or `TCP`, with repeated `OVERRIDE`, `BUSY_OVERRIDE`, `LS_OVERRIDE`, and `SIMDBUSY_OVERRIDE` bit definitions.
- `CGTT_*_CLK_CTRL` constants for SPI, PC, BCI, SQ, SQG, and SX clock control fields.
- `SPI_*` constants for wavefront lifetime counters/status, slave debug busy bits, load-balancer registers, GDS credits, export/scoreboard sizing, trap screen ranges, shader base/metadata/program pointer registers, shader program resource words, late allocation, and per-stage user-data registers.
- `SQ_*` and `SQC_*` constants for shader queue/configuration, SQC cache policy, interrupt controls, performance counters, power throttle, thread trace setup/status/word decoders, load-balance counters, SECDED/DED reporting, buffer/image resource descriptors, image samplers, flat scratch, indirect command/data, wave debug state, memory bases/configuration, and instruction encoding fields.
- `SX_*` constants for SX clock controls, debug busy words, debug mode, and performance counters.
- `TCC_*`, `TCA_*`, and `TCS_*` constants for cache control, EDC/redundancy, clock control, and performance counter select/value registers.
- `TD_*` and `TA_*` constants for texture data/address control, status, debug index/data, performance counters, scratch, base addresses, and FIFO/busy status fields.
- `SH_*` constants for hidden private base VMID and static memory configuration.
- `TCP_*` constants for invalidation/status/control, channel steering, address configuration, credits, performance counters, buffer address hashing, and EDC counters.
- The chunk-ending `TC_CFG_L1_LOAD_POLICY0__POLICY_0_MASK` and `__SHIFT` pair begins an L1 load policy field series continued in the next chunk.

These macros are intended for direct bit manipulation in register programming code, usually combined as `(value << FIELD__SHIFT) & FIELD_MASK`, or used with existing AMDGPU helpers that take register addresses from `_d.h` headers and bit fields from `_sh_mask.h`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header makes the macros available to C translation units, and all behavior happens in downstream code that reads, writes, masks, shifts, or composes GPU register values.

The logical ordering in the file is hardware-block oriented rather than executable:

- Lines 9363-10820 finish the `CGTS_CU0_LDS_SQ_CTRL_REG` entry and list clock/test controls for CU0-CU15.
- Lines 10821-11688 cover CGTT clock controls and a broad SPI shader-stage programming block, including PS, VS, GS, ES, HS, and LS resource/user-data registers.
- Lines 11689-13192 cover SQ/SQC configuration, counters, thread tracing, wave debug state, memory configuration, and instruction word field decoders.
- Lines 13193-13598 cover SX clock/debug/performance fields.
- Lines 13599-13862 cover TCC/TCA/TCS cache-control and performance counter fields.
- Lines 13863-14024 cover TA/TD control, status, debug, perf counter, base-address, and scratch fields.
- Lines 14025-14182 cover SH static/private-memory fields and the start of the TCP/TC cache-policy region.

## State And Data Flow

The chunk defines no mutable state and performs no data movement. Its data flow is compile-time substitution: each macro expands to an integer literal mask or shift amount.

The field naming scheme encodes the intended data flow:

- `*_MASK` constants identify the target bit span inside a 32-bit register word.
- `*__SHIFT` constants identify the least-significant bit position of that field.
- Single-bit fields use masks such as `0x1`, `0x80`, or `0x80000000`; multi-bit fields use contiguous spans such as `0x3c0`, `0xff000`, `0x1c0000`, or `0xf0000000`.
- Full-width data/counter fields use `0xffffffff` with shift `0x0`, for example performance counter low/high words, debug data, scratch, and base-address low words.

Important downstream state categories represented by these fields include shader program resource state (`VGPRS`, `SGPRS`, priority, float mode, cache control, LDS size, scratch enable), per-stage user SGPR/user-data apertures, SQ wave status/debug state, thread trace capture state, cache/TCP invalidation and channel steering state, TA/TD busy/debug state, and hardware performance counter select/mode/value state.

## Dependencies

This header slice depends on the rest of `gfx_7_2_sh_mask.h` for include guards and adjacent field groups. The requested range itself does not show the file prologue or epilogue.

Consumers commonly include this header with matching register address and enum headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_d.h` provides `mm...` register address macros for many names whose fields are defined here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h` provides symbolic enum values for some fields programmed with these masks and shifts.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/cik.c`, `cik_sdma.c`, `amdgpu_amdkfd_gfx_v7.c`, KFD CIK queue management, legacy DPM, CI powerplay, and CI SMU manager paths include `gfx_7_2_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.c` includes this mask header together with `gfx_7_0_d.h`, so some consumers intentionally mix GFX 7.0 addresses with GFX 7.2-style field masks.

The macros also implicitly depend on AMD GFX7 hardware register layout. No type checking ties a mask to its register address, so correctness comes from using the matching register name prefix and the appropriate ASIC generation.

## Risks And Edge Cases

- The chunk starts mid-register: `CGTS_CU0_LDS_SQ_CTRL_REG__LDS_MASK` and `__SHIFT` are at lines 9361-9362, outside this range. A per-file report must merge those two lines with this chunk to describe the full register.
- The chunk ends mid-register family: only `TC_CFG_L1_LOAD_POLICY0__POLICY_0` is visible; `POLICY_1` through later policy fields continue after line 14182.
- Because these are untyped macros, accidental use of a field mask with the wrong `mm...` register compiles cleanly and can silently program unrelated hardware bits.
- Several register families repeat nearly identical field layouts across stages, CUs, or counter slots. Copy/paste or generated-data mistakes are hard to detect by inspection, especially in CU0-CU15 `CGTS_*`, SQ performance counter, and shader-stage `SPI_SHADER_*` blocks.
- Some field names encode hardware block acronyms (`SQ`, `SQC`, `SPI`, `SX`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `TCS`) without local comments. A reader needs the AMD register manuals or adjacent driver code to know valid values, reset values, side effects, and programming order.
- Full-width masks such as `0xffffffff` are used as plain integer literals. In normal unsigned register code this is expected, but signed intermediate expressions or format assumptions in consumers can still cause review confusion.
- Status/debug/performance fields are not self-describing for access semantics. The header does not say which fields are read-only, write-one-to-clear, latch-on-read, privileged, broadcast, per-SE, or indexed through another register.
- CIK/GFX7 code includes a mixture of `gfx_7_0_d.h`, `gfx_7_2_d.h`, and `gfx_7_2_sh_mask.h`. That is established in this driver, but it raises the risk that a future edit assumes all address and field headers are from the same generated source.

## Unresolved Cross-Chunk References

- Lines before 9363 are needed to complete `CGTS_CU0_LDS_SQ_CTRL_REG` and to see the immediate predecessor `CGTS_CU0_SP0_CTRL_REG`.
- Lines after 14182 are needed to complete `TC_CFG_L1_LOAD_POLICY0` and the following TC policy/cache field definitions.
- The file-level include guard, generation provenance, and any comments outside this range are not visible in the chunk.
- Register address macros for all field prefixes in this chunk are external to this file, mainly in `gfx_7_2_d.h` or `gfx_7_0_d.h`.
- Enum/value definitions for valid field encodings are outside this range, often in `gfx_7_2_enum.h` or hardware documentation.
- Actual control-flow and side effects are in downstream AMDGPU/KFD/DPM/SMU code that includes this header and performs MMIO register reads/writes; this chunk only exposes the bitfield constants those users consume.
