# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h/chunk-0a785f70392c-00001-of-00002_research.md` |
| 2 | 262144-299694 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h/chunk-0a785f70392c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0a785f70392c-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h`

This chunk is a C preprocessor header defining bit shifts and masks for AMD SDMA3 register fields, under the `sdma3_sdma3dec` address block. It contains no executable code, types, functions, or includes beyond its own include guard. Its role is to provide ABI/hardware-facing constants used by AMD GPU driver code when encoding, decoding, or updating SDMA3 memory-mapped registers.

Important symbols are consistently named as:

- `SDMA3_<REGISTER>__<FIELD>__SHIFT`
- `SDMA3_<REGISTER>__<FIELD>_MASK`

The visible registers cover SDMA public registers, VM/context controls, queue/ring-buffer state, indirect buffer state, doorbells, power/clock controls, UTCL1 translation/cache status, error logging, performance counters, and repeated per-context queue blocks for `GFX`, `PAGE`, and `RLC0` through at least `RLC5`.

Notable configuration areas:

- Microcode access: `SDMA3_UCODE_ADDR`, `SDMA3_UCODE_DATA`, `SDMA3_UCODE_CHECKSUM`.
- VM/virtualization: `SDMA3_VM_CNTL`, `SDMA3_VM_CTX_LO/HI`, `SDMA3_VM_CTX_CNTL`, `SDMA3_ACTIVE_FCN_ID`, `SDMA3_VF_ENABLE`, `SDMA3_VIRT_RESET_REQ`.
- Context register grouping: `SDMA3_CONTEXT_REG_TYPE0..3` and `SDMA3_PUB_REG_TYPE0..3` expose bitmaps of which registers belong to context/public groups.
- SDMA engine control: `SDMA3_CNTL`, `SDMA3_FREEZE`, `SDMA3_CHICKEN_BITS`, `SDMA3_CHICKEN_BITS_2`, `SDMA3_CLK_CTRL`, `SDMA3_POWER_CNTL`.
- Ring/IB programming: repeated `*_RB_CNTL`, `*_RB_BASE`, `*_RB_RPTR`, `*_RB_WPTR`, `*_IB_CNTL`, `*_IB_BASE_*`, `*_IB_SIZE`, `*_DOORBELL`, `*_AQL_CNTL`.
- Status/debug: `SDMA3_STATUS_REG`, `SDMA3_STATUS1_REG`, `SDMA3_STATUS2_REG`, `SDMA3_STATUS3_REG`, `*_CONTEXT_STATUS`, `*_DOORBELL_LOG`.
- MMU/UTCL1: `SDMA3_UTCL1_CNTL`, `SDMA3_UTCL1_WATERMK`, `SDMA3_UTCL1_RD_STATUS`, `SDMA3_UTCL1_WR_STATUS`, invalidation and XNACK registers.
- Reliability/perf: `SDMA3_EDC_CONFIG`, `SDMA3_EDC_COUNTER`, `SDMA3_EDC_COUNTER_CLEAR`, `SDMA3_PERFMON_CNTL`, `SDMA3_PERFCOUNTER*_RESULT`.

Dependencies are purely textual: downstream C code must include this header and combine these constants with register address definitions from other headers. The masks use `L`-suffixed constants and assume 32-bit register fields. No helper macros are visible here for applying masks, so callers are responsible for shifting values into position and preserving unrelated bits.

Integration-wise, this header is part of AMDGPU ASIC register metadata. It likely pairs with a matching register offset header for SDMA3 revision `4_2_2`; this chunk only provides field layouts, not register addresses. It is especially relevant to low-level initialization, firmware loading, queue setup, VM invalidation, power management, interrupt/status handling, SR-IOV/GPU IOV isolation, and performance/debug tooling.

Risks and gotchas:

- These constants encode hardware ABI. A wrong mask or shift can program reserved bits, corrupt queue state, break VM behavior, or cause hangs.
- Many repeated register groups share identical layouts across `GFX`, `PAGE`, and `RLC*`; copy/paste similarity makes accidental use of the wrong queue prefix easy.
- Several fields are marked `RESERVED`; driver code should avoid writing non-reset values unless a hardware sequence explicitly requires it.
- Address fields often start at bit 2, 5, or 12, reflecting alignment requirements. Callers must not pass unaligned addresses without masking/checking.
- The chunk is partial: it ends in the middle of the `SDMA3_RLC5_*` block at `//SDM`, and the closing include guard is not visible.

Study notes: read this file as a hardware register schema, not normal application code. For each register operation, pair the `*_MASK` with its `*_SHIFT`, verify width from the mask, and compare with the matching register offset definition before writing driver logic. Repeated queue blocks are useful for spotting common SDMA context programming patterns.

### Chunk 2: `chunk-0a785f70392c-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h`

Partial view of an AMD SDMA3 ASIC register bitfield header. The visible chunk defines C preprocessor `#define` constants for register field shifts and masks, mostly for `SDMA3_RLC6_*` and `SDMA3_RLC7_*`, plus the tail of `SDMA3_RLC5_MIDCMD_CNTL`. There are no functions, types, runtime logic, tests, or build rules in this chunk.

Important symbol groups:

- Ring buffer control/state: `SDMA3_RLC6_RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, corresponding `_HI` registers, and the same `SDMA3_RLC7_*` forms.
- Write pointer polling: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`.
- Read pointer writeback address: `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`.
- Indirect buffer setup: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`.
- Queue/context controls: `SKIP_CNTL`, `CONTEXT_STATUS`, `PREEMPT`, `MINOR_PTR_UPDATE`.
- Doorbell and diagnostics: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `STATUS`.
- Memory/context save fields: `CSA_ADDR_LO`, `CSA_ADDR_HI`.
- AQL queue support: `RB_AQL_CNTL`.
- Mid-command capture/control: `MIDCMD_DATA0` through `MIDCMD_DATA8`, and `MIDCMD_CNTL`.

The constants encode hardware-visible bit layouts using paired names like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Examples include `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, `IB_ENABLE`, `CMD_VMID`, `CTXSW_READY`, `PREEMPTED`, `DOORBELL__ENABLE`, and `AQL_ENABLE`. Address-bearing fields often mask alignment bits, such as `ADDR_MASK 0xFFFFFFFCL` with `ADDR__SHIFT 0x2`, or `IB_BASE_LO__ADDR_MASK 0xFFFFFFE0L` with shift `0x5`.

Dependencies are limited to the C preprocessor and consumers that include this header. The visible file ends with `#endif`, so the full file has an include guard outside this chunk. The constants are likely consumed by AMDGPU SDMA register programming code together with register offset headers, but this chunk itself only provides masks and shifts.

Integration role is hardware ABI support: these definitions describe the bit-level contract for SDMA3 RLC queue/register programming. Any code writing MMIO registers, decoding status, configuring rings, enabling doorbells, or handling preemption/context status must use these exact masks to avoid setting reserved or wrong fields.

Risks and study notes:

- Values are repetitive across `RLC6` and `RLC7`; copy/paste or generator errors would be hard to spot manually.
- Mask/shift mismatches can silently corrupt hardware configuration.
- Split low/high address registers require careful alignment and 64-bit address handling.
- `L` suffix constants depend on C integer rules; consumers should avoid sign/width surprises when combining with wider types.
- The chunk starts mid-file at `A3_RLC5_MIDCMD_CNTL`, so earlier declarations, comments, register offsets, and include guard names are not visible here.
