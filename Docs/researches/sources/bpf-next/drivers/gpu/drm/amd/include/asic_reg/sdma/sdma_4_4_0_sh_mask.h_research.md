# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h/chunk-6052d78020dc-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h/chunk-6052d78020dc-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h/chunk-6052d78020dc-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h/chunk-6052d78020dc-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h/chunk-6052d78020dc-00005-of-00006_research.md` |
| 6 | 1310720-1398590 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h/chunk-6052d78020dc-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6052d78020dc-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`

**Purpose:**  
This is a hardware register bitfield mask/shift header for AMD SDMA 4.4.0, specifically the `sdma0_sdma0dec` address block. It contains only preprocessor constants: no functions, structs, or executable logic. Driver code can use these macros to compose, extract, or test fields in 32-bit SDMA MMIO registers.

**Important symbols/configuration:**  
The file defines paired `__SHIFT` and `_MASK` macros for many SDMA0 registers. Major visible groups include:

- Microcode/public setup: `SDMA0_UCODE_ADDR`, `SDMA0_UCODE_DATA`, `SDMA0_VF_ENABLE`, `SDMA0_PUB_REG_TYPE0`.
- Power/clock control: `SDMA0_POWER_CNTL`, `SDMA0_CLK_CTRL`, `SDMA_POWER_GATING`, `SDMA_PGFSM_CONFIG`, `SDMA0_ULV_CNTL`, `SDMA0_CLK_STATUS`.
- Core SDMA control/status: `SDMA0_CNTL`, `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_STATUS4_REG`.
- Memory/VM/UTCL1 handling: `SDMA0_UTCL1_CNTL`, `SDMA0_UTCL1_WATERMK`, `SDMA0_UTCL1_RD_STATUS`, `SDMA0_UTCL1_WR_STATUS`, `SDMA0_UTCL1_INV*`, `SDMA0_UTCL1_*_XNACK*`, `SDMA0_UTCL1_PAGE`.
- Error/RAS/EDC: `CC_SDMA0_EDC_CONFIG`, `SDMA0_EDC_COUNTER*`, `SDMA0_RAS_STATUS`, `SDMA0_ERROR_LOG`.
- Performance counters: `SDMA0_PERFCNT_PERFCOUNTER*_CFG`, `SDMA0_PERFCNT_PERFCOUNTER_RSLT_CNTL`, `SDMA0_PERFCNT_MISC_CNTL`, counter low/high result fields.
- Queue/ring contexts: repeated register field sets for `GFX`, `PAGE`, and `RLC0` through visible `RLC6`, including `RB_CNTL`, ring base/rptr/wptr, WPTR polling, IB control/base/size, context status, doorbell, watermark, CSA address, preempt, AQL control, minor pointer update, and mid-command data/control registers.

The naming convention is mechanically regular:  
`REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the field mask.

**Dependencies:**  
This header has no includes and depends only on the C preprocessor. It is guarded by `_sdma_4_4_0_SH_MASK_HEADER`. Consumers must pair these masks with the corresponding register offset/header definitions elsewhere; this file only defines bit layouts.

**Integration role:**  
Within the AMDGPU DRM driver, this kind of header is used by SDMA initialization, queue setup, power management, SR-IOV, fault handling, RAS reporting, and debug/status paths to safely program hardware registers. The repeated `GFX`, `PAGE`, and `RLCn` blocks indicate multiple SDMA queue contexts sharing the same field layout.

**Risks:**  
Because these are hardware ABI constants, incorrect masks or shifts can silently misprogram hardware. Several fields control privileged behavior, VMIDs, doorbells, preemption, power gating, and memory fault/XNACK handling, so mistakes can cause hangs, memory faults, missed interrupts, or security-relevant isolation issues. Reserved masks are exposed too; driver code should avoid writing reserved bits unless required by hardware documentation.

The provided chunk is incomplete and ends mid-definition at `SDMA0_RLC6_MIDCMD_DATA3__DATA3_MASK`, so later registers and the closing include guard are not visible here.

**Study notes:**  
Read this file as generated hardware metadata, not hand-written driver logic. The most important pattern is the queue-context repetition: `GFX`, `PAGE`, and `RLC0+` blocks all expose ring buffer, indirect buffer, doorbell, status, and preemption fields with mostly identical masks. For register programming, always combine a value with the matching `__SHIFT` and `_MASK`; do not assume field widths from names alone.

### Chunk 2: `chunk-6052d78020dc-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`

This chunk is a generated-style AMDGPU SDMA 4.4.0 register bitfield header. It defines C preprocessor `#define` constants for register field shifts and masks, not executable logic. The visible slice starts mid-definition and ends mid-definition, so boundary lines should be treated as incomplete.

Important symbols are organized by SDMA instance and queue/context namespace. The tail of `SDMA0_RLC6_*` and most of `SDMA0_RLC7_*` define RLC queue ring-buffer, indirect-buffer, doorbell, context-status, preemption, AQL, and mid-command fields. The `// addressBlock: sdma0_sdma1dec` marker begins SDMA1 definitions, including global controls such as `SDMA1_POWER_CNTL`, `SDMA1_CLK_CTRL`, `SDMA1_CNTL`, status registers, UTCL1 MMU/XNACK/invalidation fields, RAS/EDC counters, performance counters, and then per-queue blocks for `SDMA1_GFX`, `SDMA1_PAGE`, and `SDMA1_RLC0` through partial `SDMA1_RLC5`.

The repeated queue blocks expose a consistent hardware programming model: `*_RB_CNTL`, `*_RB_BASE[_HI]`, `*_RB_RPTR/WPTR[_HI]`, `*_RB_WPTR_POLL_*`, `*_IB_*`, `*_CONTEXT_STATUS`, `*_DOORBELL`, `*_WATERMARK`, `*_CSA_ADDR_*`, `*_PREEMPT`, `*_RB_AQL_CNTL`, `*_MINOR_PTR_UPDATE`, and `*_MIDCMD_DATA0..10/CNTL`. These macros are likely consumed alongside address/offset register headers by AMDGPU driver code that composes MMIO values using masks and shifts.

There are no visible includes, types, functions, structs, or build rules. The only dependency is the C preprocessor and the surrounding AMDGPU register-access conventions. Values such as `0xFFFFFFFFL`, `0x80000000L`, and aligned address masks like `0xFFFFFFFCL` encode hardware ABI details; changing them would directly alter register programming.

Risks are mostly data-correctness risks. A wrong mask or shift can silently corrupt hardware configuration, especially for doorbells, ring pointers, VMID fields, preemption, power, RAS, and UTCL1 fault/XNACK handling. The file is highly repetitive, so copy-generation errors are plausible; visible naming includes `SDMA1_STATUS4_REG__SRIOV_WATING_RLCV_CMD`, likely preserving a hardware-spec typo. Reserved-field masks are present and should not be casually written unless the hardware programming guide requires it.

Study notes: read each macro name as `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. Address fields often reserve low alignment bits, e.g. `ADDR__SHIFT 0x2` with `0xFFFFFFFC`, or IB base low using shift `0x5`. Queue families share near-identical layouts, so comparing `GFX`, `PAGE`, and `RLCn` blocks helps identify the stable SDMA queue interface.

### Chunk 3: `chunk-6052d78020dc-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for SDMA 4.4.0. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible region covers the tail of `SDMA1_RLC5`, complete `SDMA1_RLC6` and `SDMA1_RLC7` queue/register fields, then begins the `sdma0_sdma2dec` address block for `SDMA2`, including public SDMA engine registers and per-queue `GFX`, `PAGE`, and `RLC0` through part of `RLC5` fields.

Important symbols are all `#define` constants following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major visible register groups include ring buffer controls (`*_RB_CNTL`, base/rptr/wptr registers, writeback and polling addresses), indirect buffer controls (`*_IB_CNTL`, `*_IB_BASE_*`, `*_IB_SIZE`), context status/preemption (`*_CONTEXT_STATUS`, `*_PREEMPT`, `*_MIDCMD_*`), doorbell handling (`*_DOORBELL`, `*_DOORBELL_OFFSET`, `*_DOORBELL_LOG`), SDMA2 global control/status (`SDMA2_CNTL`, `SDMA2_STATUS*_REG`, `SDMA2_POWER_CNTL`, `SDMA2_CLK_CTRL`, `SDMA2_FREEZE`), UTCL1/MMU-related diagnostics (`SDMA2_UTCL1_*`, XNACK/page/invalidation fields), RAS/EDC counters, performance counters, and queue variants for `SDMA2_GFX`, `SDMA2_PAGE`, and `SDMA2_RLC0`-`RLC4`.

There are no includes, functions, structs, enums, or local dependencies visible in this chunk. Its dependency direction is outward: driver code can include this header to compose, mask, or decode MMIO register values. The constants encode hardware ABI details, so users of this file rely on exact bit positions and masks matching the ASIC register specification.

Integration role is low-level hardware register access support for the AMD DRM driver. The repeated queue blocks show that different SDMA queue contexts share the same field layout with different register prefixes. For example, `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, `IB_ENABLE`, `CMD_VMID`, `CTXSW_READY`, `PREEMPTED`, `AQL_ENABLE`, and `MIDCMD_CNTL` fields recur across `GFX`, `PAGE`, and `RLCn` contexts.

Risks are mostly correctness and maintainability risks from generated register metadata. A wrong mask or shift would silently corrupt hardware programming. The chunk begins and ends mid-definition, so this is not independently parseable as shown. Many masks use `L`-suffixed constants, including high-bit values such as `0x80000000L`; consumers should use appropriate unsigned-width handling to avoid sign-extension or comparison surprises on platforms where `long` size/sign matters. Reserved fields are exposed as masks in several registers, so driver code should avoid writing reserved bits unless explicitly required elsewhere.

Study notes: treat this file as a register map, not driver behavior. To understand actual behavior, search for these symbols in SDMA setup, ring management, doorbell, VM/XNACK, RAS, and perf counter code. The recurring layouts make it useful to compare one queue family against another for copy-paste or generation errors, especially `SDMA2_GFX_*`, `SDMA2_PAGE_*`, and `SDMA2_RLCn_*`.

### Chunk 4: `chunk-6052d78020dc-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`

This chunk is part of an AMDGPU ASIC register bitfield mask header for SDMA 4.4.0. It defines C preprocessor constants for register field shifts and masks, used by driver code to compose, update, and decode 32-bit MMIO register values for SDMA engines and queues.

Important visible symbol groups:

- `SDMA2_RLC5_*`, `SDMA2_RLC6_*`, `SDMA2_RLC7_*`: repeated per-RLC queue definitions for SDMA2 ring buffers, indirect buffers, doorbells, context status, preemption, AQL controls, write-pointer polling, CSA addresses, and mid-command state.
- `SDMA3_*`: begins the `sdma0_sdma3dec` address block and defines public SDMA3 engine controls, status, power/clock controls, UTCL1/MMU fault and XNACK registers, performance counters, RAS/error status, scratch RAM, CE controls, and queue register groups.
- `SDMA3_GFX_*`, `SDMA3_PAGE_*`, `SDMA3_RLC0_*` through partial `SDMA3_RLC4_*`: queue-specific register layouts for graphics, page, and RLC queues.
- Common register patterns include `RB_CNTL`, `RB_BASE(_HI)`, `RB_RPTR(_HI)`, `RB_WPTR(_HI)`, `RB_WPTR_POLL_CNTL`, `IB_CNTL`, `IB_BASE_LO/HI`, `IB_SIZE`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `WATERMARK`, `PREEMPT`, `MIDCMD_DATA0..10`, and `MIDCMD_CNTL`.

Dependencies are implicit rather than expressed in this chunk: it is a pure macro header with no includes, functions, structs, or executable code visible. Consumers are expected to combine these `__SHIFT` and `MASK` constants with register address definitions from companion headers and helper macros elsewhere in the driver.

Integration role: this file is ABI/binary-tooling-relevant because the constants encode hardware register layouts. Driver code that programs SDMA queues depends on these exact bit positions for ring enablement, VMID selection, endian/swap behavior, writeback, doorbell signaling, preemption, context switching, MMU/XNACK handling, RAS status reporting, and performance counter setup.

Risks:

- The chunk begins and ends mid-file, so nearby include guards, generated-file provenance, and complete register coverage are not visible.
- The repeated queue blocks are mechanically similar; copy/generated errors in a single mask or shift would be hard to notice but could corrupt hardware programming.
- Address alignment is encoded through masks such as `0xFFFFFFFCL`, `0xFFFFFFE0L`, and split high/low address fields; callers must preserve required alignment.
- Several fields are marked `RESERVED`; writing nonzero values through broad masks could violate hardware expectations.
- Status and fault registers expose multi-bit fields, not only booleans, for example exception, XNACK, queue ID, command op, and error counters.

Study notes: treat this as a hardware schema, not logic. The key pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values should be shifted into place and masked, while decoded values should be masked then shifted back. The RLC/GFX/PAGE queue blocks share nearly identical layouts, suggesting driver code may index queues and select register bases elsewhere.

### Chunk 5: `chunk-6052d78020dc-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`

This chunk is a generated-style C header fragment defining bitfield shifts and masks for AMD SDMA 4.4.0 registers. It contains no executable code, structs, enums, or includes in the visible range; its role is to give driver code symbolic constants for packing, masking, and decoding 32-bit MMIO register fields.

Important visible symbol groups:

- `SDMA3_RLC4_*` through `SDMA3_RLC7_*`: repeated queue/context register fields for RLC queues 4-7, including ring-buffer control, base addresses, read/write pointers, write-pointer polling, indirect buffer control, context status, doorbells, watermarks, CSA addresses, preemption, AQL control, and mid-command state.
- `SDMA4_*`: begins a new `addressBlock: sdma0_sdma4dec`, covering public SDMA4 engine registers such as microcode access, VF enable, power/clock controls, global control, status registers, UTCL1 controls/status/XNACK/invalidation fields, EDC/RAS counters, perf counters, scratch RAM, and CE control.
- `SDMA4_GFX_*`, `SDMA4_PAGE_*`, `SDMA4_RLC0_*` through visible `SDMA4_RLC3_*`: queue-specific register masks using the same pattern as the SDMA3 RLC queues.

The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the raw bit mask. Many address fields encode alignment directly in the mask/shift, for example low address fields often shift by `0x2` or `0x5` and mask off low bits (`0xFFFFFFFCL`, `0xFFFFFFE0L`). High address registers are usually full-width or limited-width masks such as `0xFFFFFFFFL` or `0x00FFFFFFL`.

Dependencies are implicit C preprocessor use only. Consumers are expected to combine these constants with register read/write helpers elsewhere; this chunk does not show those helpers or the companion register-offset definitions. The values are ABI/binary-tooling relevant because they describe the hardware register layout used for MMIO programming and diagnostics.

Integration role: this header lets AMD DRM SDMA code avoid hard-coded bit positions when configuring rings, indirect buffers, doorbells, VMID ownership, power management, clock gating, perf counters, UTCL1 behavior, RAS/EDC status, and queue preemption. The repeated GFX/PAGE/RLC queue layouts suggest common queue programming code can be parameterized by register prefix or generated offsets.

Risks and review points:

- The chunk starts and ends mid-file, including a truncated first/last macro line, so include guards, provenance, and full symbol coverage are not visible.
- These constants must match hardware documentation exactly; a one-bit error can corrupt queue setup, doorbell handling, address programming, or fault decoding.
- Reserved-field masks are present and should not be casually written unless surrounding code explicitly preserves hardware-required values.
- Address split fields require careful 64-bit handling and alignment before masking.
- Many blocks are mechanically repeated; copy/paste or generator errors would be hard to spot without comparison tooling.

Study notes: read this as a register schema, not logic. Focus on queue lifecycle fields (`RB_CNTL`, `RB_BASE*`, `RB_RPTR*`, `RB_WPTR*`, `DOORBELL*`), execution fields (`IB_*`, `MIDCMD_*`, `PREEMPT`), and diagnostic fields (`STATUS*`, `UTCL1_*`, `RAS_STATUS`, `EDC_COUNTER*`) when tracing SDMA behavior.

### Chunk 6: `chunk-6052d78020dc-00006-of-00006`

## Chunk: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`

**Purpose:**  
This chunk is a generated-style AMD GPU SDMA 4.4.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, focused on RLC SDMA contexts `RLC3` through `RLC7`.

**Important symbols/configuration:**  
The visible macros follow the pattern:

- `SDMA4_RLC<n>_<REGISTER>__<FIELD>__SHIFT`
- `SDMA4_RLC<n>_<REGISTER>__<FIELD>_MASK`

Covered register groups include ring buffer control, base pointers, read/write pointers, writeback polling, indirect buffer control, context status, doorbell handling, watermarking, preemption, AQL control, minor pointer update, and mid-command state.

Key repeated fields across `RLC4`-`RLC7` include:

- `RB_CNTL`: `RB_ENABLE`, `RB_SIZE`, swap controls, read-pointer writeback, privilege, VMID.
- `IB_CNTL`: `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`.
- `CONTEXT_STATUS`: selected/idle/expired/exception/context-switch/preempt state bits.
- `DOORBELL` and `DOORBELL_OFFSET`: doorbell enable/captured state and offset encoding.
- `RB_AQL_CNTL`: AQL enablement, packet size, and packet step.
- `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL`: mid-command capture/control state.

**Dependencies:**  
This chunk has no function bodies or includes visible. Its only dependency is on C preprocessor use by other driver code that writes or reads SDMA registers using these mask/shift constants. The `L` suffix indicates long integer constants, typical for register bit masks in kernel headers.

**Integration role:**  
The header provides ABI-like hardware register layout constants for AMD DRM SDMA programming. Driver code can compose register values by shifting field values with `__SHIFT` and masking with `_MASK`, or decode register reads with the same definitions. Because this is hardware-facing, correctness of every bit position matters.

**Risks:**  

- The chunk begins mid-definition with `MASK 0x00000100L`, so the first visible line is incomplete and cannot be interpreted safely in isolation.
- The macros are highly repetitive; copy-generation mistakes would be hard to spot manually but could misprogram a specific RLC context.
- Address fields have alignment-sensitive masks, e.g. low address fields using shifts `0x2` or `0x5`; callers must pass properly aligned addresses.
- Several size/count masks are limited, such as `0x000FFFFF`, so oversized values must be validated before encoding elsewhere.
- `CONTEXT_STATUS__EXCEPTION_MASK` spans `0x00000070L` while its shift is `0x4`, implying a multi-bit exception field rather than a single flag.

**Study notes:**  
This chunk shows that `RLC4` through `RLC7` appear structurally identical in the visible region, with the same fields and mask values repeated per context. `RLC3` is visible only from its later registers onward. For maintainers, this file should be treated as register-spec data rather than ordinary handwritten logic; review should focus on matching hardware documentation and ensuring consumers use masks/shifts consistently.
