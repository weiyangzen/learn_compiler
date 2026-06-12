# Chunk Research: chunk_479ba1bc96f6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 5131-7587

## Scope

This chunk is a generated register bitfield mask/shift slice for AMD GC 11.0.0 graphics core registers. It defines preprocessor constants only; there are no C functions, structs, enums, or executable statements.

The requested range starts inside the `gc_sdma0_sdma1hypdec` address block with the final `SDMA1_UCODE_DATA__VALUE_MASK` line, then covers complete blocks for SDMA performance counters, GRBM, CP, PA/GE/WD/IA, SQ, and most of the SHS/SPI texture-front-end transition. It ends inside `TA_CNTL_AUX`, before `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` on line 7588 and before the following `TA_CNTL2` register.

Address blocks visible in this range:

- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma1perfsdec`: SDMA performance counter configuration and select registers.
- `gc_sdma0_sdma0perfddec` and `gc_sdma0_sdma1perfddec`: SDMA performance counter result low/high registers.
- `gc_sdma0_sdma0pwrdec` and `gc_sdma0_sdma1pwrdec`: empty address-block markers in this slice.
- `gc_grbmdec`: graphics register bus manager control, busy/status, soft reset, trap, error, scratch, UTCL2 invalidation, fence, and power fields.
- `gc_cpdec`: command processor debug/status/busy/stall counters, queue thresholds/availability, ring read/write pointers, command data, debug data, and privilege violation fields.
- `gc_padec`: primitive assembler / geometry / work distributor / IA UTCL1 / VGT / GE control and status fields.
- `gc_sqdec`: shader queue and shader processor configuration, DSM/error-injection controls, watchpoint controls, indirect indexing/data, and SQ command fields.
- `gc_shsdec`: SX debug plus SPI wave, lifetime, load-balance, GDS credit, export/scoreboard size, active-count, and trap-screen fields.
- `gc_tpdec`: texture data/address control fields through most of `TA_CNTL_AUX`.

## APIs And Data Model

The public API of this chunk is a set of C preprocessor symbols using the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask.

The constants are intended to be paired with register access helpers elsewhere in the AMDGPU driver, such as field packing/extraction macros that combine a value with the `__SHIFT` and `MASK` symbols. Register addresses are not defined here; they are expected to come from the paired GC 11.0.0 offset headers and other generated ASIC register headers.

Major field groups represented here include:

- SDMA1 microcode address/data and F32 thread control bits, including halt, checksum clear, reset, enable, and thread priorities.
- SDMA0/SDMA1 performance counter selection, mode, enable/clear, result selection, trigger, and 64-bit low/high result data fields.
- GRBM idle/busy state, request-pending state, clock/power controls, soft-reset bits, trap matching fields, read/write error reporting, IH credit, UTCL2 invalidation range, invalid-pipe selection, fence ranges, and scratch registers.
- CP CPC/CPF/CPC/MEC status and busy/stall fields, queue and ring status fields, instruction/header dump pointers, ROQ/STQ/MEQ thresholds and availability, command index/data, and privilege violation address reporting.
- PA/GE/WD/IA fields for FIFO depths, latency/QOS, UTCL1 control/status, shader-array configuration, geometry status, primitive config, and pipeline control.
- SQ/SQC/LDS/SP fields for cache configuration, wave priority, FIFO sizes, DSM irritator and error injection, arbitration, interrupt masking, watchpoints, indirect register access, and SQ commands.
- SX/SPI fields for blend/export debug toggles, pixel-shader wave IDs, DSM and EDC counts, per-CU offsets, wave lifetime limits/statuses, load-balance counters, WGP masks, GDS credits, export/scoreboard buffer sizing, CSQ active-wave counts, and trap-screen base/mask/GPR-min registers.
- TD/TA fields for TD busy/scratch state, texture-address credits, sampling/filtering behavior, determinism disables, cubemap clamping, and truncation behavior.

## Control Flow

No control flow is implemented in this chunk. Preprocessor expansion is the only compile-time behavior.

Runtime control flow is created by external code that includes this header and uses these symbols to compose MMIO register writes or decode MMIO register reads. For example, a caller may test a GRBM busy mask during idle polling, program SDMA performance counter select/mode fields before sampling counters, or build SQ/SPI debug commands with the listed command, queue, wave, VMID, and watchpoint fields. Those reads and writes are outside this chunk.

## State And Dependencies

This chunk has no software-owned mutable state. It describes hardware state encoded in GC 11.0.0 MMIO registers.

The constants depend on the generated register specification remaining synchronized across related headers:

- Register address symbols must come from the matching `gc_11_0_0_offset.h`-style generated files.
- Call sites must use the same ASIC generation; these masks should not be mixed with different GC versions unless the register layout is known to be compatible.
- Multiword registers such as SDMA performance counter low/high values and trap-screen low/high base addresses depend on neighboring fields being interpreted together by the caller.
- Repeated register families such as `SDMA0_*`/`SDMA1_*`, `GRBM_STATUS_SE0` through `GRBM_STATUS_SE5`, `SQ_WATCH0` through `SQ_WATCH3`, and `SPI_CSQ_WF_ACTIVE_COUNT_0` through `_3` rely on external code selecting the correct instance.

## Risks

The main risk is generated-data integrity. A wrong mask, shift, register prefix, or instance number can still compile cleanly while causing incorrect hardware programming or misdecoded status. This is especially risky in the repeated SDMA, SE, watchpoint, lifetime-status, and active-count families where many fields differ only by a digit.

Some masks cover high bits, including `0x80000000L`, `0xC0000000L`, and `0xFFFFFFFFL`. Callers should handle these as register-width bit patterns rather than signed arithmetic values, particularly in code paths that cast through narrower integer types.

Several fields control debug, reset, error-injection, trap, clock/power, cache, and determinism behavior. Incorrect writes through these masks could hang queues, disturb wave execution, mask interrupts, trigger soft resets, inject errors, alter texture sampling behavior, or make idle/status polling unreliable.

The chunk boundary itself is a review risk. Line 5131 is the final mask of `SDMA1_UCODE_DATA`, whose register comment and shift definition start before this range. Line 7587 stops before the final mask for `TA_CNTL_AUX__ARRAY_ROUND_MODE`, so parsers or reviewers limited strictly to this chunk will see an incomplete `TA_CNTL_AUX` register definition.

## Unresolved Cross-Chunk References

- The `SDMA1_UCODE_DATA` comment and `VALUE__SHIFT` definition are at lines 5129-5130, immediately before this chunk.
- The `gc_sdma0_sdma1hypdec` address-block marker and earlier `SDMA1_UCODE_ADDR` definitions are outside the requested range.
- `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` is on line 7588, immediately after this chunk; `TA_CNTL2` starts at line 7589.
- The include guard, provenance comments, and any generated-file metadata for this header are outside this chunk.
- Register address definitions and call sites that use these masks are in other generated headers and AMDGPU source files, not in this chunk.
