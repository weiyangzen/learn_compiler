# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h/chunk-5e5b8d5de095-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h/chunk-5e5b8d5de095-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h/chunk-5e5b8d5de095-00003-of-00004_research.md` |
| 4 | 786432-790032 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h/chunk-5e5b8d5de095-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5e5b8d5de095-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`

**Purpose:** Partial AMD GPU register-offset header for GC 9.4.3 hardware. It defines preprocessor constants mapping named graphics-core registers to numeric offsets, plus matching `*_BASE_IDX` constants used to select an address base/index.

**Important symbols/configuration:** The file starts with an MIT-style AMD copyright/license and include guard `_gc_9_4_3_OFFSET_HEADER`. Visible content is entirely `#define` data, organized by commented `addressBlock` and `base address` groups. Major visible blocks include `xcd0_gc_grbmdec`, `cpdec`, `padec`, `sqdec`, `shsdec`, `tpdec`, `gdsdec`, `rbdec`, `ea_gceadec`, `ea_gceadec2`, `rmi_rmidec`, `utcl2_*`, `tcdec`, and the beginning of `shdec`.

Registers cover GRBM control/status/reset, command processor status/ring pointers, primitive assembly and scan converter controls, SQ/SQC shader and trace/debug registers, SPI shader/wavefront controls, texture/cache blocks, GDS, render backend/tile mode configuration, graphics client/EA arbitration, RMI/UTCL2/VM paging and invalidation registers, and shader program/user-data registers for PS/VS/ES/LS. Most `*_BASE_IDX` values are `0`; visible exception: `regGCEA_ICG_CTRL_BASE_IDX` is `1`.

**Dependencies:** No visible includes or type dependencies. This is pure C preprocessor data. Its practical users are expected to include it and pass the `reg*` offsets and `*_BASE_IDX` values into register access helpers elsewhere, but those helpers are not visible in this chunk.

**Integration role:** This file is ABI/binary-tooling relevant because the constants encode hardware MMIO/register-space layout. Driver code that programs queues, shaders, VM contexts, cache invalidation, fault handling, ECC/EDC status, or debug/perf counters depends on these numeric values matching the ASIC register spec.

**Risks:** Offset changes are high risk: an incorrect constant can read or write the wrong hardware register. Several names intentionally alias the same offset, such as `regCP_RB0_RPTR`/`regCP_RB_RPTR`, many `regSQ_*` decode aliases at `0x037f`, and multiple thread-trace word aliases at `0x03b0`/`0x03b1`; consumers must not assume one symbol per address. The chunk is incomplete and ends mid-`regSPI_SHADER_USER_DATA_LS_*`, so the closing include guard and later registers are not visible.

**Study notes:** Treat this as generated or spec-derived register-map data, not behavioral code. Preserve grouping comments when comparing with hardware docs. Pay attention to address-block boundaries, repeated register families, and `BASE_IDX` differences; they are as important as the numeric offsets for correct register addressing.

### Chunk 2: `chunk-5e5b8d5de095-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`

This chunk is a partial view of an AMDGPU GC 9.4.3 register-offset header. It consists entirely of C preprocessor `#define` constants mapping symbolic register names to numeric register offsets, plus paired `_BASE_IDX` macros selecting a base-address index. It is ABI/binary-tooling-relevant because these constants are used by low-level driver code to program GPU MMIO/register packets accurately.

Important visible register groups:

- Shader user data and compute dispatch registers:
  - `regSPI_SHADER_USER_DATA_LS_14` through `_31`
  - `regSPI_SHADER_USER_DATA_COMMON_0` through `_31`
  - `regCOMPUTE_DISPATCH_INITIATOR`, `regCOMPUTE_DIM_X/Y/Z`, `regCOMPUTE_START_X/Y/Z`
  - `regCOMPUTE_PGM_LO/HI`, `regCOMPUTE_PGM_RSRC1/2/3`
  - `regCOMPUTE_USER_DATA_0` through `_15`
- Command processor and ring-buffer control under `xcd0_gc_cppdec`:
  - `regCP_RB*_BASE`, `regCP_RB*_CNTL`, `regCP_RB*_WPTR`, `regCP_RB*_RPTR_ADDR`
  - interrupt/status registers such as `regCP_INT_CNTL`, `regCP_INT_STATUS`, `regCP_FATAL_ERROR`
  - VMID, priority, doorbell, ECC, debug, and firmware program counter registers
- Doorbell/scheduler and MQD-related CP registers under `xcd0_gc_cppdec2`:
  - `regCP_RB_DOORBELL_CONTROL_SCH_0` through `_7`
  - `regCP_GFX_MQD_CONTROL`, `regCP_GFX_MQD_BASE_ADDR`, `regCP_RB_STATUS`
- SPI, HQD, TCP, GDS, RAS, and graphics context register blocks:
  - SPI arbitration/debug/resource reservation registers
  - HQD queue registers such as `regCP_HQD_ACTIVE`, `regCP_HQD_PQ_*`, `regCP_HQD_AQL_*`
  - TCP watchpoint and UTCL1-related registers
  - GDS VMID/resource/context-switch counters
  - RAS signature registers
  - Graphics pipeline state registers for DB, PA, CB, VGT, SPI, viewport/scissor, blend, depth/stencil, color target, streamout, and draw setup

Configuration pattern:

- Most early blocks use `_BASE_IDX 0`.
- The `xcd0_gc_gfxdec0` and `xcd0_gc_gfxudec` blocks use `_BASE_IDX 1`.
- Address-block comments provide hardware block grouping and base-address hints, for example:
  - `xcd0_gc_cppdec`, base address `0xc080`
  - `xcd0_gc_cppdec2`, base address `0xc600`
  - `xcd0_gc_spipdec`, base address `0xc700`
  - `xcd0_gc_gfxdec0`, base address `0x28000`
  - `xcd0_gc_gfxudec`, base address `0x30000`

Dependencies are implicit: this header depends on consumers knowing how to combine register offsets with base-index tables and how to access registers through AMDGPU register read/write helpers or packet-building code. No functions, structs, includes, or type definitions are visible in this chunk.

Integration role: this file is a hardware address map for the GC 9.4.3 ASIC generation. Driver code can refer to symbolic names like `regCP_HQD_PQ_CONTROL` instead of hard-coded offsets. The repeated aliases, such as `regCP_RB0_BASE` and `regCP_RB_BASE` sharing `0x1040`, preserve compatibility with different naming conventions for the same register.

Risks:

- These constants must exactly match the hardware specification; an incorrect offset can program the wrong GPU register.
- Aliased registers sharing offsets can be confusing during maintenance or automated analysis.
- Sequential register families are easy to update mechanically, but off-by-one errors would be hard to spot by review alone.
- Because this is a partial chunk, the include guards, generated-file metadata, surrounding register families, and any comments explaining generation provenance are not visible.

Study notes:

- Treat this as generated or spec-derived register metadata, not hand-written logic.
- Pay attention to `_BASE_IDX`; the same numeric offset can mean different physical addresses depending on the selected base block.
- The visible transition from compute/CP/SPI/HQD/TCP/GDS/RAS blocks into `gfxdec0` shows the file covers both command/compute infrastructure and graphics pipeline state.
- Register families often encode hardware multiplicity directly in the macro name: VMIDs `0..15`, color targets `0..7`, viewports `0..15`, queues/rings, and per-CU reservation controls.

### Chunk 3: `chunk-5e5b8d5de095-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`

This chunk is a register-offset definition header for AMD GC 9.4.3 GPU hardware. It consists entirely of preprocessor constants mapping symbolic register names to hexadecimal offsets plus companion `*_BASE_IDX` macros, almost all set to `1`. The visible file portion is data/configuration for low-level GPU register access, not executable logic.

Important symbol families include command processor registers such as `regCP_*` for pipeline stats, scratch registers, atomics, DMA, coherency, indirect buffers, metadata, index/dispatch addresses, and microcode-facing state. Graphics pipeline blocks are represented by `regVGT_*`, `regPA_*`, `regSPI_*`, `regSQ_*`, `regDB_*`, `regGDS_*`, and many performance counter pairs. RLC-related blocks are especially dense: `regRLC_*` covers control/status, safe mode, timers, power gating, load balancing, GPM/SRM state, UTCL1/UTCL2 status, SMU messaging, semaphores, error status, and GPU IOV virtualization registers.

The chunk is organized by hardware `addressBlock` comments, with visible blocks including `xcd0_gc_gccanedec`, `xcd0_gc_perfddec`, UTCL2 perf/result/config blocks, `xcd0_gc_perfsdec`, `xcd0_gc_gdflldec`, `xcd0_gc_rlcpdec`, `xcd0_gc_pwrdec`, `xcd0_gc_hypdec`, `xcd0_gc_utcl2_vmsharedhvdec`, `xcd0_gc_pspdec`, and the start of `sqind`. These comments give base addresses such as `0x34000`, `0x36000`, `0x3b000`, and `0x3e000`, while the macros define compact register identifiers such as `0x3000`, `0x3c80`, `0x4c00`, or `0x5814`.

There are intentional alias-style definitions where multiple symbolic names share the same offset, for example `regCP_ATOMIC_PREOP_LO` and `regCP_ME_ATOMIC_PREOP_LO`, several `CP_HYP_*` and non-HYP microcode address/data names, and `GRBM_CAM_*` / `GRBM_HYP_CAM_*`. Any tooling that consumes this header should preserve duplicate mappings instead of assuming one unique name per offset.

Dependencies are minimal in the visible chunk: there are no includes, structs, functions, conditionals, or type definitions. Integration is via C preprocessor symbols used by AMD GPU driver code or register tooling to issue MMIO/register reads and writes against the correct ASIC-specific addresses. Because these constants describe hardware ABI, incorrect edits can break firmware loading, perf counter collection, power management, virtualization, error reporting, or command processor behavior.

Risks and study notes: the chunk starts and ends mid-file, so include guards, generation metadata, earlier/later blocks, and the complete `ixSQ_WAVE_PC_HI` definition are not visible. Many counters are split into `_LO`/`_HI` pairs, but ordering is not uniform everywhere, so consumers should not infer address order mechanically without checking definitions. The repeated `*_BASE_IDX 1` convention appears central to register-base selection. Treat this as generated or spec-derived hardware data: changes should be validated against the matching ASIC register reference rather than hand-edited casually.

### Chunk 4: `chunk-5e5b8d5de095-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`

This chunk is the tail of a register-offset header for the `gc_9_4_3` block. Its visible purpose is to map symbolic SQ/wavefront-related register names to fixed numeric offsets via `#define`, so other driver code can issue register accesses without hardcoding literals.

Important visible symbols:
- Instruction/debug/flush offsets: `ixSQ_WAVE_INST_DW0`, `ixSQ_WAVE_INST_DW1`, `ixSQ_WAVE_IB_DBG0`, `ixSQ_WAVE_IB_DBG1`, `ixSQ_WAVE_FLUSH_IB`.
- Temporary wave registers: `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`, laid out contiguously from `0x026c` to `0x027b`.
- Other wave state: `ixSQ_WAVE_M0`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`.
- Interrupt-word aliases: `ixSQ_INTERRUPT_WORD_AUTO_*`, `ixSQ_INTERRUPT_WORD_CMN_*`, and `ixSQ_INTERRUPT_WORD_WAVE_*` all resolve to the same offset `0x20c0`, suggesting multiple semantic interpretations of one register location.

Dependencies and integration role:
- This header depends only on the C preprocessor in the visible chunk; no types, functions, or includes are shown.
- It acts as low-level integration glue between AMD DRM driver code and hardware-specific register layouts. Any code that reads or writes SQ/wave state for this ASIC version would consume these constants.

Risks:
- Multiple names sharing `0x20c0` can hide misuse: code may appear to access distinct registers when it is actually using one shared offset.
- These are raw untyped macros, so mixing this header with offsets from a different ASIC generation would compile cleanly but target the wrong registers.
- The file is version-specific (`gc_9_4_3` in the path), so accidental cross-version reuse is a practical maintenance hazard.

Study notes:
- The contiguous `TTMP` range is a useful anchor for recognizing wave temporary-register numbering in call sites.
- `EXEC_LO`/`EXEC_HI` being split confirms a multiword execution-mask representation.
- The chunk ends at `#endif`, so this is the file’s closing section rather than a complete view of the register map.
