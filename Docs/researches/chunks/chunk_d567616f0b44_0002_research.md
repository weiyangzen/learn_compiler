# Chunk Research: chunk_d567616f0b44_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`
Line range: 2439-4850

## Scope

This chunk is a middle slice of the generated AMD SDMA 4.4.0 register-offset header. It contains C preprocessor constants for SDMA MMIO register offsets and their matching `_BASE_IDX` selector macros.

The range starts inside the tail of the `sdma0_sdma2dec` address block at `regSDMA2_PAGE_MIDCMD_DATA10` and continues through all SDMA2 RLC queues, the complete `sdma0_sdma3dec` block, and most of `sdma0_sdma4dec`. It ends mid-`SDMA4_RLC3` at `regSDMA4_RLC3_MIDCMD_DATA1_BASE_IDX`; later `SDMA4_RLC3` mid-command registers and `SDMA4_RLC4..7` are outside this chunk.

The content is data-only. In this range there are 2,404 `#define` lines: 1,202 register or CC offset macros and 1,202 matching `_BASE_IDX` macros. There are no functions, structs, enums, conditionals, loops, inline helpers, or executable C statements.

## APIs And Data Defined

The exported API surface is the macro set whose names begin with `regSDMA2_`, `regSDMA3_`, `regSDMA4_`, `regCC_SDMA3_`, and `regCC_SDMA4_`. Consumers include this header and pass selected offsets to AMDGPU/SOC15 register-access helpers or use them in register tables.

Visible macro families are:

- `SDMA2_PAGE` tail: only `MIDCMD_DATA10` and `MIDCMD_CNTL` are visible in this chunk. The rest of the page queue register family begins before line 2439.
- `SDMA2_RLC0` through `SDMA2_RLC7`: complete repeated RLC queue blocks. Each RLC block defines ring-buffer control/base/read/write pointer offsets, write-pointer polling, read-pointer memory address, indirect-buffer registers, skip/context/doorbell/status registers, CSA address registers, preempt/dummy/AQL/minor-pointer controls, and `MIDCMD_DATA0..10` plus `MIDCMD_CNTL`.
- `SDMA3` global instance block under `sdma0_sdma3dec` at base address `0x79000`: microcode address/data/checksum, VF enable, context-group boundary, power/clock/control/chicken, GB address configuration, fetch/status/program/read-burst/HBM/freeze/phase/BA/ID/version/EDC/CC/atomic/UTCL1/physical/error/public dummy/F32/perfcnt/CRD/ULV/EA/status4/scratch/CE/RAS/clock-status registers.
- `SDMA3_GFX`, `SDMA3_PAGE`, and `SDMA3_RLC0..7`: complete queue-channel register blocks following the same ring-buffer, IB, doorbell, status, CSA, preempt, AQL, pointer-update, and mid-command layout.
- `SDMA4` global instance block under `sdma0_sdma4dec` at base address `0x7a000`: the same global SDMA instance register families as SDMA3, including `regCC_SDMA4_EDC_CONFIG`.
- `SDMA4_GFX`, `SDMA4_PAGE`, and `SDMA4_RLC0..2`: complete queue-channel blocks matching the SDMA3 layout.
- `SDMA4_RLC3`: partial queue block from `RB_CNTL` through `MIDCMD_DATA1`; the remaining mid-command data/control registers continue after this chunk.

Every non-CC register macro has a paired `_BASE_IDX` macro with value `0` in this slice. The numeric offsets are already expanded values, not local zero-based offsets within the textual address block. For example, SDMA3 starts at `regSDMA3_UCODE_ADDR 0x1d1a0`, and SDMA4 starts at `regSDMA4_UCODE_ADDR 0x1d5a0`.

## Control Flow

There is no runtime control flow in this chunk. Ordering is generated textual ordering by SDMA instance and repeated queue channel.

The indirect consuming flow is:

1. A SDMA 4.4 implementation includes `sdma_4_4_0_offset.h` and its matching `sdma_4_4_0_sh_mask.h`.
2. Driver code selects an offset macro for a register in an SDMA instance or queue.
3. The offset is combined with SOC15/amdgpu register-base machinery or passed through helper code that derives per-instance addresses.
4. Register reads/writes affect hardware SDMA state such as firmware loading, queue setup, ring pointers, doorbells, RAS counters, performance counters, UTCL1 behavior, preemption, and mid-command save/restore state.

The visible direct include in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`. That file defines per-instance offsets for SDMA1..4 and a helper that maps SDMA0-relative offsets to a selected SDMA instance for register access. The chunk itself does not invoke those helpers.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes. Its macros become compile-time constants.

State affected by consumers includes:

- SDMA firmware interface state through `UCODE_ADDR`, `UCODE_DATA`, and `UCODE_CHECKSUM`.
- Instance control and mode state through VF enable, context grouping, power, clock, control, chicken, GB address configuration, BA threshold, phase quantum, HBM page, freeze, relax-ordering, and RAS/status registers.
- RAS and error-counting state through EDC counters, `regCC_SDMA*_EDC_CONFIG`, `ERROR_LOG`, and `RAS_STATUS`.
- Address translation and memory-system behavior through `UTCL1_*`, physical address, EA debug/address-index, CRD, and ULV controls.
- Queue execution state for GFX, PAGE, and RLC channels through ring-buffer base/read/write pointers, write-pointer poll addresses, IB base/size/read pointer, skip/context status, doorbell and doorbell offset/log, CSA save area addresses, preempt controls, AQL controls, and minor pointer update.
- Mid-command state through `MIDCMD_DATA*` and `MIDCMD_CNTL`, likely used by command preemption or context save/restore paths.
- Performance and diagnostic state through perfcounter configuration/value pairs, public dummy registers, scratch RAM address/data, F32 controls/counters, and status registers.

Because this is an offset header, semantic meaning of individual bits is not present here. Bit layout and field names live in the matching shift/mask header.

## Dependencies

- Matching field masks and shifts are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`.
- The direct C include found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`, which includes this offset header, the matching shift/mask header, `soc15.h`, and AMDGPU/RAS headers.
- AMDGPU register access depends on helpers/macros such as `RREG32`, `WREG32`, SOC15 register entry/field helpers, and per-instance offset translation.
- The generated header guard and license/header comments are outside this chunk at the top of the file; the closing `#endif` is outside this chunk at the bottom.
- Adjacent generated headers `sdma_4_4_2_offset.h` and `sdma_4_4_2_sh_mask.h` exist in the same directory for a nearby SDMA revision, but this chunk belongs specifically to SDMA 4.4.0.

## Risks And Invariants

- Numeric offsets are an ASIC ABI. A one-digit change can compile cleanly while redirecting a register access to the wrong hardware register.
- Macro names are API tokens. Consumers may reference exact names or use token-pasting patterns over instance/channel/register names; renaming, changing `reg`/`regCC` prefixes, or changing queue indices would be a source-level break.
- `_BASE_IDX` values are uniformly `0` in this chunk and must stay paired with the correct register macro. Losing or misaligning a `_BASE_IDX` macro can break SOC15 register table construction even when the offset macro remains present.
- The repeated RLC blocks are regular but not self-validating. Off-by-one queue numbering or copy/paste drift across `RLC0..7` would be hard to detect by compilation alone.
- The chunk starts and ends inside generated blocks. Completeness checks that only inspect this range may falsely report missing `SDMA2_PAGE` or `SDMA4_RLC3` registers unless merged with neighboring chunks.
- Several register names imply high-impact hardware state, including doorbells, write pointers, preemption, CSA addresses, RAS counters, and UTCL1 controls. Incorrect offsets can affect queue execution, GPU reset/recovery, fault handling, or diagnostics.
- There is no local provenance for the generated numbers. Correctness depends on the upstream AMD register database/generator, not on logic in this repository.

## Unresolved Cross-Chunk References

- The `sdma0_sdma2dec` block starts before line 2439. This chunk only sees the tail of `SDMA2_PAGE`; earlier `SDMA2` global, `GFX`, and most `PAGE` offsets are in the previous chunk.
- The `SDMA4_RLC3` block continues after line 4850 with `MIDCMD_DATA2..10` and `MIDCMD_CNTL`; `SDMA4_RLC4..7` and the closing `#endif` are also outside this chunk.
- Field-level interpretation for every offset requires `sdma_4_4_0_sh_mask.h`, which is outside this chunk.
- Use-site behavior for most queue macros is not visible from this header slice. The visible include user `sdma_v4_4.c` mainly shows include and per-instance register-offset machinery; broader read/write paths may reference these macros indirectly or through tables in adjacent code.
- The relationship between the textual address-block base comments and the already-expanded macro values requires whole-file context and the SOC15 register-base model; this chunk alone should not be treated as a complete address map.
