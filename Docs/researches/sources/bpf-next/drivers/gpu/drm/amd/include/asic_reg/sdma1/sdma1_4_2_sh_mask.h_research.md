# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h/chunk-dcbf5906921b-00001-of-00002_research.md` |
| 2 | 262144-298934 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h/chunk-dcbf5906921b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-dcbf5906921b-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h`

This chunk is an AMD GPU register bitfield header for the SDMA1 4.2 block. It contains preprocessor constants mapping hardware register fields to `__SHIFT` offsets and `MASK` values, intended for low-level register read/modify/write code elsewhere in the DRM AMDGPU driver stack. The visible file is data-only: no functions, structs, includes, or executable logic.

Important symbols are grouped by register comments such as `//SDMA1_CNTL`, `//SDMA1_STATUS_REG`, and `//SDMA1_GFX_RB_CNTL`. Each field follows the pattern `SDMA1_<REG>__<FIELD>__SHIFT` and `SDMA1_<REG>__<FIELD>_MASK`. Visible register groups cover SDMA microcode access, VM context control, virtualization reset/VF enablement, public/context register type masks, MMHUB control, power/clock control, command/status reporting, UTCL1/XNACK/page fault controls, performance counters, IOV violation logging, and queue/context control for `GFX`, `PAGE`, and `RLC0` through partially visible `RLC5`.

The header guard is `_sdma1_4_2_0_SH_MASK_HEADER`. The chunk begins at the file start but ends mid-definition at `SDMA1_RLC5_MIDCMD_CNTL__SPLIT_ST...`, so the final field definitions and closing `#endif` are not visible here.

Dependencies are implicit rather than textual. Consumers must combine these masks with matching register address definitions from companion ASIC register headers and with AMDGPU register helper macros. The constants encode ABI-like hardware contracts: bit positions, reserved regions, queue layout, interrupt enables, VMID/VFID fields, and address alignment requirements such as masks ending in `...FFFC` or `...FFE0`.

Integration role: this header lets driver code configure and inspect SDMA1 queues, indirect buffers, doorbells, writeback pointers, context switching/preemption, power management, cache/TLB behavior, ECC/EDC reporting, and performance monitoring without hard-coding bit numbers inline.

Risks: any incorrect shift or mask can silently corrupt hardware programming. Reserved masks are documented as named constants but should not be written casually. Several queue register families are mechanically repeated across `GFX`, `PAGE`, and `RLC*`; copy/paste drift is a realistic maintenance risk. Address fields with alignment masks require callers to shift and validate addresses correctly.

Study notes: read this file as a register schema, not normal C logic. Useful landmarks are `SDMA1_CNTL` for global enable/interrupt behavior, `SDMA1_STATUS*_REG` for idle/stall/debug state, `SDMA1_UTCL1_*` for VM/page/XNACK behavior, and the repeated `*_RB_*`, `*_IB_*`, `*_DOORBELL*`, `*_CONTEXT_STATUS`, and `*_MIDCMD_*` groups for per-queue execution state.

### Chunk 2: `chunk-dcbf5906921b-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for SDMA1 4.2. It defines `#define` constants for register field shifts and masks, specifically the tail of an RLC5 control field and full repeated register groups for `SDMA1_RLC6_*` and `SDMA1_RLC7_*`.

Important symbols are the `__SHIFT` and `__MASK` macros for SDMA ring/context programming. The RLC6/RLC7 groups expose ring buffer control (`RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`), write-pointer polling (`RB_WPTR_POLL_CNTL`, poll address registers), indirect buffer control (`IB_CNTL`, `IB_BASE_*`, `IB_SIZE`, `IB_RPTR`, `IB_OFFSET`), context/preemption state (`CONTEXT_STATUS`, `PREEMPT`, `MIDCMD_*`), doorbell plumbing (`DOORBELL`, `DOORBELL_OFFSET`, `DOORBELL_LOG`), context save area addresses (`CSA_ADDR_*`), AQL queue controls (`RB_AQL_CNTL`), and status/watermark registers.

There are no functions, types, or runtime logic in this visible chunk. Its dependencies are implicit: C/C++ preprocessor inclusion by AMD DRM driver code that reads/writes MMIO registers and needs stable mask/shift constants. The file ends with `#endif`, so this is the end of a guarded header; the opening guard and any includes are outside the provided chunk.

Integration role: these constants are ABI/hardware-contract relevant. Driver code likely composes register values by shifting fields according to `*_SHIFT` and masking with `*_MASK`. The duplicated RLC6/RLC7 layout suggests per-context SDMA queue programming where each RLC instance has the same register schema but distinct register addresses defined elsewhere.

Risks: incorrect masks or shifts would directly corrupt hardware register programming. Address fields show alignment assumptions, for example low address masks such as `0xFFFFFFFCL` with shift `0x2`, and IB base low using shift `0x5`/mask `0xFFFFFFE0L`; callers must preserve those alignments. Several masks cover full 32-bit values (`0xFFFFFFFFL`), so signedness and integer width matter if used in expressions without fixed-width casts. Because this appears generated, manual edits are high-risk and should be checked against the ASIC register source.

Study notes: RLC6 and RLC7 are structurally identical in this chunk, making them useful for pattern comparison. Key operational areas to trace in consumers are ring setup, doorbell enable/offset setup, writeback pointer configuration, IB execution, context switch/preemption handling, and AQL enablement.
