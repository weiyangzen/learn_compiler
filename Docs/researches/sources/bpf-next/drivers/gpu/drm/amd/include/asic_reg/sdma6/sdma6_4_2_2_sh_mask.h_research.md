# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h/chunk-7403a651669d-00001-of-00002_research.md` |
| 2 | 262144-299694 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h/chunk-7403a651669d-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7403a651669d-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h`

This chunk is an AMDGPU register bitfield header for the `sdma6_sdma6dec` address block. It defines C preprocessor constants for SDMA6 register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; consumers use these macros to pack, unpack, set, clear, or test fields in memory-mapped SDMA registers.

Important visible register groups include public SDMA control/status registers, context register type maps, VM/virtualization controls, MMHUB/power/clock controls, UTCL1 invalidation and XNACK registers, EDC/error/perf counters, GPU IOV violation logging, and many queue/context blocks. Queue blocks are repeated with nearly identical layouts for `GFX`, `PAGE`, and `RLC0` through at least `RLC5` in this chunk: ring buffer control/base/read/write pointers, write-pointer polling, indirect buffer control/base/size, context status, doorbell, watermark, CSA address, preempt, AQL, minor pointer update, and mid-command data/control.

Dependencies are implicit: this header is meant to be included by AMD DRM driver code alongside matching register offset headers. The constants depend on hardware documentation/register generation consistency, not on local functions or types. Masks are 32-bit literal values with `L` suffixes, so callers must handle integer width and signedness carefully when combining them with wider values or address calculations.

Integration role is low-level ABI/hardware binding. The names and bit positions are effectively part of the driver’s contract with SDMA6.4.2.2 hardware. Higher-level driver code can remain readable by using symbolic masks such as `SDMA6_CNTL__TRAP_ENABLE_MASK`, `SDMA6_GFX_RB_CNTL__RB_ENABLE_MASK`, or `SDMA6_UTCL1_RD_STATUS__PAGE_FAULT_MASK` instead of raw hex constants.

Risks are mostly correctness and maintenance risks. A wrong shift or mask can silently program the wrong hardware bits, break queue setup, corrupt VM behavior, mis-handle power/clock gating, or misdiagnose faults. Repeated register families increase copy/paste risk. Reserved fields are exposed as masks in several places; driver code should avoid writing nonzero reserved bits unless hardware documentation explicitly requires it. Address fields often have alignment-implied shifts, such as low bits masked off for pointer/address registers, so callers must preserve required alignment.

Study notes: read this together with the corresponding SDMA6 register offset header and the code that performs `RREG32`/`WREG32` access. Focus first on `SDMA6_CNTL`, `SDMA6_STATUS*_REG`, `SDMA6_GFX_*`, `SDMA6_PAGE_*`, and `SDMA6_RLC*_*` to understand queue enablement and status. Then inspect `UTCL1`, `VM`, and `GPU_IOV` fields for fault handling and virtualization behavior. This chunk is partial and ends mid-token after `//SDM`, so later definitions are not visible here.

### Chunk 2: `chunk-7403a651669d-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h`

Partial chunk of an AMDGPU SDMA6 register bitfield mask/shift header. The visible code defines C preprocessor constants for SDMA6 RLC queue contexts, mainly `RLC6` and `RLC7`, with the tail of `RLC5_MIDCMD_CNTL` at the start. It ends with `#endif`, so this is the final chunk of the header.

Purpose: provide symbolic bit shifts and masks for programming or decoding SDMA6 hardware registers. Each register field has a `__SHIFT` and `__MASK` macro, e.g. `SDMA6_RLC6_RB_CNTL__RB_ENABLE__SHIFT` and `SDMA6_RLC6_RB_CNTL__RB_ENABLE_MASK`.

Important register groups visible:

- Ring buffer control: `SDMA6_RLC6_RB_CNTL`, `SDMA6_RLC7_RB_CNTL`
  - Fields include enable, size, swap enable, read-pointer writeback, privilege, and VMID.
- Ring buffer pointers and bases:
  - `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`
  - Mostly full-width `0xFFFFFFFFL` masks, with high/base address constraints where applicable.
- Write-pointer polling:
  - `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`
  - Includes enable, byte swap, 32-bit polling, frequency, idle count, and aligned address fields.
- Indirect buffer control:
  - `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`
  - Address and offset fields use alignment masks such as `0x003FFFFCL` and `0xFFFFFFE0L`.
- Context/preemption/status:
  - `CONTEXT_STATUS`, `PREEMPT`, `STATUS`
  - Tracks selected, idle, expired, exception, context-switch readiness, preempted state, and write-pointer update state.
- Doorbell handling:
  - `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`
  - Includes enable/captured bits, backend error, logged data, and aligned offset.
- Mid-command state:
  - `MIDCMD_DATA0` through `MIDCMD_DATA8`
  - `MIDCMD_CNTL` fields include `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- AQL support:
  - `RB_AQL_CNTL` defines `AQL_ENABLE`, `AQL_PACKET_SIZE`, and `PACKET_STEP`.

Dependencies are purely preprocessor-level. This chunk declares no functions, structs, includes, or executable logic. It is intended to be consumed by AMDGPU driver code that needs stable names for hardware register bit manipulation.

Integration role: this header is ABI/binary-tooling relevant because these constants encode exact hardware register layouts. Driver code likely combines masks and shifts to write MMIO registers or interpret register dumps. The duplicated `RLC6` and `RLC7` blocks indicate separate queue/context instances with matching layouts.

Risks:

- Incorrect masks or shifts would directly corrupt hardware programming or status decoding.
- Many address fields require alignment, visible in masks ending in `...FC` or `...E0`; callers must not assume arbitrary byte addresses are accepted.
- The `L` suffix makes constants `long`; portability depends on the surrounding kernel style and compiler assumptions, though this is conventional in generated AMD register headers.
- The visible chunk is repetitive and likely generated; manual edits would be error-prone.

Study notes: read each macro name as `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. To set a field, shift the value by `__SHIFT` and mask with `__MASK`. To decode a field, mask first, then shift down. The `RLC6` and `RLC7` sections are structurally parallel, so differences between them should be treated suspiciously unless confirmed elsewhere.
