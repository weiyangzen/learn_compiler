# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h/chunk-d184325a327b-00001-of-00002_research.md` |
| 2 | 262144-303734 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h/chunk-d184325a327b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d184325a327b-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h`

**Purpose:**  
This header defines bit-field shift and mask constants for AMD SDMA0 register programming, apparently for SDMA hardware version `4_2_0`. It is register-description source used by driver code to compose, extract, and validate MMIO register values without hard-coded bit arithmetic.

**Important symbols/configuration:**  
The file is entirely preprocessor definitions under `_sdma0_4_2_0_SH_MASK_HEADER`. Each register field has paired macros:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Visible register groups include SDMA microcode access, VM context controls, virtualization reset/VF state, public register type maps, power/clock control, status/debug counters, UTCL1 translation/cache state, doorbell handling, ring-buffer/IB controls, context status, preemption, AQL controls, and mid-command state.

Notable families:

- `SDMA0_UCODE_*`: microcode address/data/checksum fields.
- `SDMA0_VM_*`, `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VF_ENABLE`: VM and SR-IOV/VF-related control.
- `SDMA0_CONTEXT_REG_TYPE*`, `SDMA0_PUB_REG_TYPE*`: bitmaps classifying accessible/context/public registers.
- `SDMA0_POWER_CNTL`, `SDMA0_CLK_CTRL`, `SDMA_POWER_GATING`, `SDMA_PGFSM_*`, `SDMA0_ULV_CNTL`: power, clock, and low-voltage controls.
- `SDMA0_STATUS*`, `SDMA0_UTCL1_*`, `SDMA0_ERROR_LOG`, `SDMA0_GPU_IOV_VIOLATION_LOG`: status, fault, translation, and violation reporting.
- Queue/context families: `SDMA0_GFX_*`, `SDMA0_PAGE_*`, `SDMA0_RLC0_*` through visible `SDMA0_RLC5_*`, each repeating ring buffer, IB, doorbell, watermark, CSA, preempt, AQL, and mid-command fields.

**Dependencies:**  
No includes or type dependencies are visible. Consumers depend on Linux/AMDGPU register helper conventions that combine these masks and shifts with register address definitions from companion headers. The constants use `L`-suffixed integer literals, so callers should be careful with signedness and width when mixing with 64-bit address calculations.

**Integration role:**  
This is low-level hardware ABI data for the AMD DRM driver. It likely pairs with an address header for SDMA0 4.2 registers and is consumed by initialization, ring setup, interrupt handling, power management, virtualization, and diagnostic paths. The duplicated queue families indicate the same SDMA programming model is exposed for graphics, page, and multiple RLC contexts.

**Risks:**  
Incorrect masks or shifts directly cause bad MMIO programming, which can break GPU scheduling, DMA, VM fault handling, power gating, or SR-IOV isolation. Address fields often require alignment, visible in shifts like `0x2`, `0x5`, or `0xc`; callers must not pass raw byte addresses without applying the documented field extraction pattern. Several reserved masks exist and should not be written casually. This chunk is incomplete and stops at `SDMA0_RLC5_DUMMY_REG__DUMMY__SHIFT`, so later definitions and the closing include guard are not visible.

**Study notes:**  
Read this as generated register metadata, not business logic. The main pattern is `value = (field << SHIFT) & MASK` and extraction is `(reg & MASK) >> SHIFT`. Compare repeated families such as `GFX`, `PAGE`, and `RLCn` to understand which queues share identical layout. For debugging, status groups like `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_UTCL1_RD_STATUS`, and `SDMA0_UTCL1_WR_STATUS` are the most useful landmarks.

### Chunk 2: `chunk-d184325a327b-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_sh_mask.h`

This chunk is a generated-style AMDGPU SDMA0 v4.2 register bitfield header. It defines C preprocessor constants for register field shifts and masks, covering the tail of `SDMA0_RLC5_*` and nearly complete repeated blocks for `SDMA0_RLC6_*` and `SDMA0_RLC7_*`.

Important symbols are all `#define`s, with the naming pattern:

`SDMA0_RLC<n>_<REGISTER>__<FIELD>__SHIFT`  
`SDMA0_RLC<n>_<REGISTER>__<FIELD>_MASK`

Visible register groups describe SDMA ring/context controls:

- Ring buffer setup: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_WPTR`, high pointer halves.
- Write pointer polling: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI/LO`.
- Read pointer writeback address: `RB_RPTR_ADDR_HI/LO`.
- Indirect buffer control/state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO/HI`, `IB_SIZE`, `IB_SUB_REMAIN`.
- Context/preemption/status: `CONTEXT_STATUS`, `PREEMPT`, `STATUS`, `SKIP_CNTL`.
- Doorbell support: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`.
- Queue metadata: `WATERMARK`, `CSA_ADDR_LO/HI`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`.
- Mid-command state capture: `MIDCMD_DATA0` through `MIDCMD_DATA8`, plus `MIDCMD_CNTL`.

Dependencies are minimal and preprocessor-only. The file exposes constants to C code that programs or decodes AMD SDMA hardware registers; this chunk itself declares no functions, structs, includes, or executable logic. The trailing `#endif` shows this is inside a header guard, but the opening guard is outside the provided chunk.

Integration role: these masks and shifts are hardware ABI definitions for AMDGPU DRM driver code. Driver register access helpers can use them to compose MMIO register values, extract status bits, configure ring buffers, enable doorbells, set VMIDs, program IB addresses, and inspect context/preemption state for SDMA0 RLC queues 5-7.

Risks and caveats:

- This file is hardware-contract data; incorrect masks or shifts can cause broken GPU scheduling, bad DMA queue setup, or register writes to reserved bits.
- The visible chunk starts mid-definition with a stray-looking `0x0`, so the first complete symbol context is partial.
- Address fields intentionally mask off low alignment bits in several `_LO` registers, e.g. `ADDR_MASK 0xFFFFFFFCL` with shift `0x2`, and `IB_BASE_LO` using shift `0x5` / mask `0xFFFFFFE0L`.
- The repeated RLC6/RLC7 blocks are structurally identical in this chunk; edits should preserve repetition unless hardware documentation says otherwise.
- Constants use `L` suffixes, so consumers should be careful with signedness/width when combining with 32-bit register values.

Study notes: treat this as generated register metadata, not hand-authored driver behavior. The useful mental model is “field layout map” for SDMA0 RLC queue instances: `_SHIFT` says where a field begins, `_MASK` says which register bits belong to it. The behavior emerges only where other driver code reads or writes these macros.
