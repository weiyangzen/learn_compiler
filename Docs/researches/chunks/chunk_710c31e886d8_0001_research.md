# Chunk Research: chunk_710c31e886d8_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`
Line range: 1-2489

## Scope

This chunk is the beginning of the generated GC 11.0.0 register-offset header used by AMDGPU DRM code. It contains the copyright/license prologue, opens the `_gc_11_0_0_OFFSET_HEADER` include guard, and defines register offset macros plus paired `_BASE_IDX` macros for several graphics core address blocks.

The chunk contains preprocessor constants only. There are no C functions, structs, enums, inline helpers, executable branches, loops, or runtime state mutations.

## APIs and Exposed Constants

The public API surface is the macro namespace exported by the header:

- Include guard: `_gc_11_0_0_OFFSET_HEADER`.
- Register offset macros of the form `reg<REGISTER_NAME>`.
- Register base-index macros of the form `reg<REGISTER_NAME>_BASE_IDX`.

Each register macro maps a symbolic AMD GPU register name to a numeric offset. Each `_BASE_IDX` macro maps the same register to an address-space/base-table index used by AMDGPU register access helpers. In this chunk, most normal GC/MMIO blocks use base index `0`, while SDMA hypervisor and SDMA performance blocks use base index `1`.

Address blocks visible in this range:

- `gc_sdma0_sdma0dec`, base address comment `0x4980`, defining SDMA0 core/status/control registers and SDMA0 queue 0-7 register groups.
- `gc_sdma0_sdma1dec`, base address comment `0x6180`, defining the analogous SDMA1 core/status/control registers and SDMA1 queue 0-7 register groups.
- `gc_sdma0_sdma0hypdec`, base address comment `0x3e200`, defining SDMA0 microcode and F32 control registers with `_BASE_IDX` `1`.
- `gc_sdma0_sdma1hypdec`, base address comment `0x3e280`, defining SDMA1 microcode and F32 control registers with `_BASE_IDX` `1`.
- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma1perfsdec`, base address comments `0x37880` and `0x378b0`, defining SDMA performance-counter configuration/select registers.
- `gc_sdma0_sdma0perfddec` and `gc_sdma0_sdma1perfddec`, base address comments `0x35980` and `0x359b0`, defining SDMA performance-counter result registers.
- `gc_grbmdec`, base address comment `0x8000`, defining GRBM control/status/reset/trap/scratch and related registers.
- `gc_cpdec`, base address comment `0x8200`, defining command processor debug/status/stall/busy, ring read-pointer, queue threshold, command-index/data, and privilege-violation registers.
- `gc_padec`, base address comment `0x8800`, defining primitive assembler / geometry / frontend status, QoS, UTCL1, shader-array, and pipe-control registers.
- `gc_sqdec`, base address comment `0x8c00`, defining shader queue/config/debug/watch/indirect-command registers.
- `gc_shsdec`, base address comment `0x9000`, defining shader/SPI/SX debug, lifetime, load-balancing, active-wave, and trap-screen registers.
- `gc_tpdec`, base address comment `0x9400`, defining texture data/address status, DSM, control, and scratch registers.
- `gc_gdsdec`, base address comment `0x9700`, defining global data share config/status/fault/EDC/DSM registers.
- `gc_rbdec`, base address comment `0x9800`, defining depth/color backend debug, stutter, FIFO, cache, DCC, address config, and backend-map registers.
- `gc_gceadec`, base address comment `0xa800`, beginning graphics core memory/IO arbitration map, priority, urgency, and combine-flush register definitions.

The chunk has 2397 `#define` lines in total, including the include guard and register/base-index pairs.

## Control Flow

There is no runtime control flow. The only compile-time control structure is the include guard:

- `#ifndef _gc_11_0_0_OFFSET_HEADER`
- `#define _gc_11_0_0_OFFSET_HEADER`

The guard is opened in this chunk but not closed within the line range. Consumers rely on later chunks of the same file to provide the matching `#endif`.

## State and Data Model

The file models hardware state indirectly by assigning stable symbolic names to MMIO/register offsets. It does not allocate or modify software state.

The strongest repeated data pattern is the SDMA queue layout:

- SDMA0 and SDMA1 each define queue groups `QUEUE0` through `QUEUE7`.
- Each queue group repeats ring-buffer registers (`RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`).
- Each group repeats indirect-buffer registers (`IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`).
- Each group repeats scheduling, doorbell, context-save, preemption, polling, AQL, minor-pointer, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL` registers.

The two SDMA engines are structurally mirrored, with SDMA1 offsets shifted upward from SDMA0. This makes the chunk easy for generated-code consumers to index by engine and queue, but the header itself exposes only individual macros rather than arrays or formulas.

## Dependencies

Direct dependencies are minimal:

- Standard C preprocessor support for `#ifndef` and `#define`.
- Include ordering in users that need these symbolic offsets.
- AMDGPU register access helpers elsewhere in the driver that interpret `reg...` offset macros and `_BASE_IDX` values.
- Companion generated headers for the same ASIC generation that provide bit masks, shifts, or field definitions. This file supplies offsets only.

The comments naming address blocks and base addresses are informational. The actual values used by C compilation are the macro values.

## Risks and Edge Cases

- Generated-header correctness is critical. A wrong numeric offset or `_BASE_IDX` can make driver code access the wrong hardware register, causing GPU hangs, failed initialization, invalid telemetry, or subtle corruption.
- Register names are globally exposed preprocessor symbols. Collisions are possible if another included header defines the same macro name differently. This is especially visible for generic names such as `regCHICKEN_BITS`, `regGB_ADDR_CONFIG`, and aliases such as `regCP_RB0_RPTR` and `regCP_RB_RPTR` sharing the same offset.
- The SDMA queue definitions are highly repetitive. Manual edits would be error-prone; this file should be treated as generated data and regenerated from the authoritative register database where possible.
- The `_BASE_IDX` value is part of the address calculation contract. Base index `0` versus `1` must match the register access path used by consumers.
- This chunk ends inside the `gc_gceadec` address block, after `regGCEA_IO_WR_COMBINE_FLUSH_BASE_IDX`. Additional GCEA registers and the include-guard closing directive are outside this chunk.

## Unresolved Cross-Chunk References

- The matching `#endif` for `_gc_11_0_0_OFFSET_HEADER` is not in this line range.
- The `gc_gceadec` block continues after line 2489; later GCEA IO/memory arbitration registers are outside this chunk.
- Bitfield semantics for these registers are not present here and should be resolved in companion mask/shift headers, likely adjacent generated GC 11.0.0 headers.
- Runtime users of these macros are outside this file. Callers that pair `reg...` and `reg..._BASE_IDX` with AMDGPU read/write helpers must be reviewed in implementation chunks, not inferred from this offset table alone.
