# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h/chunk-bbd75cb0d244-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h/chunk-bbd75cb0d244-00002-of-00003_research.md` |
| 3 | 524288-564870 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h/chunk-bbd75cb0d244-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bbd75cb0d244-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`

This chunk is a generated-style AMDGPU SDMA 4.4.0 register offset header. It defines preprocessor constants mapping named SDMA hardware registers to numeric register offsets, plus a matching `*_BASE_IDX` macro for each visible register. The file starts with an AMD MIT-style license and an include guard `_sdma_4_4_0_OFFSET_HEADER`; the closing guard is not visible in this partial chunk.

Important visible structure:

- Address blocks are grouped by comments:
  - `sdma0_sdma0dec`, base address `0x4980`, defines `regSDMA0_*`.
  - `sdma0_sdma1dec`, base address `0x6180`, defines `regSDMA1_*`.
  - `sdma0_sdma2dec`, base address `0x78000`, begins defining `regSDMA2_*` before the chunk cuts off.
- Visible register families include microcode access (`UCODE_ADDR`, `UCODE_DATA`, `UCODE_CHECKSUM`), control/status (`CNTL`, `STATUS*_REG`, `ERROR_LOG`, `RAS_STATUS`), power/clocking (`POWER_CNTL`, `CLK_CTRL`, `POWER_CNTL_IDLE`), UTCL1/MMU-related registers, perf counters, scratch RAM, and SDMA queue programming registers.
- Queue/context blocks repeat for `GFX`, `PAGE`, and `RLC0` through `RLC7`, with consistent ring-buffer and IB programming symbols such as `*_RB_CNTL`, `*_RB_BASE`, `*_RB_RPTR`, `*_RB_WPTR`, `*_IB_CNTL`, `*_IB_BASE_LO`, `*_IB_BASE_HI`, `*_DOORBELL`, `*_PREEMPT`, `*_CSA_ADDR_*`, `*_RB_AQL_CNTL`, and `*_MIDCMD_DATA*`.

There are no C types, functions, includes, or executable logic in this visible chunk. Its only dependency is the C preprocessor and whatever AMDGPU register access code includes it. It likely integrates with driver code that passes these offsets into MMIO/register accessor macros, while separate headers would normally define bit fields/masks.

Risks and study notes:

- These constants are hardware ABI: incorrect values can break SDMA initialization, queue submission, doorbells, preemption, RAS/error handling, or perf counter access.
- The repeated layout is intentional; avoid hand-editing individual replicated blocks unless validating against the ASIC register source.
- `*_BASE_IDX` is `0` for every visible macro, so callers may rely on a single register base index for this IP block.
- `regSDMA_POWER_GATING` and `regSDMA_PGFSM_*` appear in the SDMA0 block without an SDMA instance number, suggesting shared SDMA power-gating registers in the visible map.
- The chunk ends mid-definition at `regSDMA2_PAGE_MIDCMD_DATA9_BASE_IDX`, so SDMA2 and any later instances/registers cannot be fully assessed from this prompt.

### Chunk 2: `chunk-bbd75cb0d244-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`

This chunk is a generated-style AMDGPU register offset header for SDMA 4.4.0 hardware. It exposes preprocessor constants mapping SDMA register symbolic names to MMIO register offsets, plus matching `_BASE_IDX` constants. The visible range covers the end of `SDMA2`, the full visible `SDMA3` block, and the beginning of `SDMA4`.

Important symbols are all `#define` register aliases, including:

- `regSDMA2_RLC0_*` through `regSDMA2_RLC7_*`
- `regSDMA3_*`, with address block comment `sdma0_sdma3dec` and base address `0x79000`
- `regSDMA4_*`, with address block comment `sdma0_sdma4dec` and base address `0x7a000`
- per-engine control/status registers such as `UCODE_ADDR`, `UCODE_DATA`, `POWER_CNTL`, `CLK_CTRL`, `CNTL`, `STATUS*_REG`, `RAS_STATUS`, `CLK_STATUS`
- queue/context register families for `GFX`, `PAGE`, and `RLC0` through `RLC7`: `RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, `IB_*`, `DOORBELL`, `STATUS`, `PREEMPT`, `MIDCMD_DATA*`, and `MIDCMD_CNTL`

The file has no functions, types, includes, or runtime logic in this chunk. Its dependency surface is purely C preprocessor use: driver code can include it and pass these constants to AMDGPU register access macros. The `_BASE_IDX` values are uniformly `0` in the visible section, likely pairing each offset with a register base-index convention used by AMD register access helpers.

Integration role: this header is part of the DRM AMD ASIC register database. It provides ABI-adjacent hardware constants for SDMA engines, so correctness matters for firmware loading, queue setup, doorbell handling, indirect buffers, preemption, performance counters, RAS/EDC reporting, and low-level diagnostics.

Risks are mostly data integrity risks. A wrong offset silently targets the wrong hardware register. The chunk also shows repeated register layouts across engines and queues, which makes copy/paste or generator errors hard to spot by review. The provided chunk begins mid-file and ends mid-definition, so include guards, provenance comments, and the rest of `SDMA4` are not visible.

Study notes: recognize the repeated stride pattern. `SDMA3` starts at `0x1d1a0`; `SDMA4` starts at `0x1d5a0`, a `0x400` register-offset delta. Within each SDMA instance, `GFX`, `PAGE`, and `RLCn` queues repeat a common ring-buffer/IB/status/preempt/mid-command layout. This repetition is useful when validating generated offsets or comparing engine instances.

### Chunk 3: `chunk-bbd75cb0d244-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`

This chunk is the tail of an AMDGPU SDMA 4.4.0 register-offset header. It defines preprocessor constants mapping SDMA4 RLC queue/register names to hexadecimal register offsets, plus matching `_BASE_IDX` constants. The visible file ends with `#endif`, so this is part of a guarded C header.

Important symbols are grouped by RLC instance:

- Partial `regSDMA4_RLC3_MIDCMD_DATA2` through `DATA10`, plus `regSDMA4_RLC3_MIDCMD_CNTL`.
- Full repeated blocks for `regSDMA4_RLC4_*`, `regSDMA4_RLC5_*`, `regSDMA4_RLC6_*`, and `regSDMA4_RLC7_*`.
- Each RLC block includes ring-buffer registers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, poll control/address registers, and `RB_AQL_CNTL`.
- Indirect-buffer registers include `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Context/control/status registers include `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `PREEMPT`, `DUMMY_REG`, and `MINOR_PTR_UPDATE`.
- Mid-command save/restore or inspection slots appear as `MIDCMD_DATA0` through `MIDCMD_DATA10`, followed by `MIDCMD_CNTL`.

All visible `_BASE_IDX` macros are defined as `0`, indicating these offsets use the same base index in the surrounding register access scheme. The register offsets progress in regular per-RLC strides: for example, `RLC4_RB_CNTL` starts at `0x1d830`, `RLC5_RB_CNTL` at `0x1d888`, `RLC6_RB_CNTL` at `0x1d8e0`, and `RLC7_RB_CNTL` at `0x1d938`.

Dependencies are purely preprocessor-level: this chunk declares constants and contains no functions, types, includes, or executable logic. Its integration role is to provide symbolic register names for AMD DRM/AMDGPU SDMA code that reads or writes hardware registers.

Risks are mostly data correctness risks. A wrong offset, swapped high/low address register, missing `_BASE_IDX`, or inconsistent stride would cause register programming bugs that may only appear on matching ASICs. The leading standalone `0` at the start of the chunk is likely the tail of a truncated previous line, so this chunk alone should not be treated as syntactically complete before that point.

Study notes: this is generated-style hardware ABI surface. Review it by checking naming regularity, offset stride, high/low register pairing, and consistency across RLC instances rather than looking for control flow.
