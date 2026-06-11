# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h/chunk-821546a0bfe1-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h/chunk-821546a0bfe1-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h/chunk-821546a0bfe1-00003-of-00004_research.md` |
| 4 | 786432-815581 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h/chunk-821546a0bfe1-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-821546a0bfe1-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 9.4.2 graphics IP block. It contains preprocessor constants mapping symbolic register names to numeric offsets, grouped by hardware `addressBlock` comments and documented base addresses. The file is protected by `_gc_9_4_2_OFFSET_HEADER`.

Important symbols are almost entirely `#define`s. Two naming families appear:

- `ix...` indirect-register offsets, especially DIDT throttling/EDC controls such as `ixDIDT_SQ_CTRL0`, `ixDIDT_DB_EDC_STATUS`, `ixDIDT_TCP_EDC_THRESHOLD`.
- `reg...` MMIO/register offsets, usually paired with `reg..._BASE_IDX`.

Visible address blocks include `didtind`, `gc_cpdec`, `gc_cppdec`, `gc_cppdec2`, `gc_cpphqddec`, `gc_didtdec`, `gc_ea_gceadec`, `gc_ea_gceadec2`, `gc_ea_pwrdec`, `gc_gccacdec`, `gc_gdsdec`, `gc_gdspdec`, and the start of `gc_gfxdec0`.

The `BASE_IDX` constants are important configuration metadata. Most command processor, GCEA, DIDT, CAC, and GDS blocks use base index `0`; the power register `regGCEA_CGTT_CLK_CTRL_BASE_IDX` and graphics context registers in `gc_gfxdec0` use base index `1`. Driver code using these macros likely combines offset plus base-index selection through AMDGPU register access helpers.

The chunk defines major GPU subsystems:

- Command processor status, queue, ring buffer, interrupt, VMID, doorbell, preemption, and ECC registers: `regCP_*`, `regCPC_*`, `regCPF_*`, `regCPG_*`.
- HQD/MQD queue state for compute/graphics scheduling: `regCP_HQD_*`, `regCP_MQD_*`.
- DIDT/CAC/EDC power and throttling controls: `ixDIDT_*`, `regGC_DIDT_*`, `regGC_EDC_*`, `regGC_THROTTLE_*`.
- GCEA memory/address normalization, arbitration, priority, EDC, DSM, and performance-counter registers: `regGCEA_*`.
- GDS VMID partitioning, GWS/OA resources, resets, context-switch counters, and EDC counters: `regGDS_*`.
- Graphics pipeline state offsets in `gc_gfxdec0`: depth buffer, color buffer, scissor/viewport, shader interpolation, primitive assembly, tessellation, streamout, antialiasing, and rasterization registers.

Dependencies are minimal at the source level: this header has no includes and exports only macros. Its consumers depend on exact macro names and numeric values. It likely pairs with other generated headers for masks/shifts and register access helpers, but those files are not visible in this chunk.

Integration role: this is low-level ABI/hardware interface material. These constants let C driver code refer to hardware registers symbolically while emitting exact offsets expected by GC 9.4.2 silicon. Because the values encode a hardware contract, correctness matters more than local readability.

Risks and cautions:

- Several aliases intentionally share the same offset, such as `regCP_RB0_RPTR`/`regCP_RB_RPTR`, `regCP_RB0_BASE`/`regCP_RB_BASE`, `regCP_ECC_DMA_FIRST_OCCURRENCE`/`regCP_ECC_FIRSTOCCURRENCE`, and `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`. Consumers must preserve aliases if different code paths use different naming conventions.
- Offsets are grouped under comments with base addresses, but the macro values are not full physical addresses. Using them without the correct base/index helper would target the wrong register space.
- `BASE_IDX` changes from `0` to `1` across blocks; assuming one global base index would be unsafe.
- The chunk ends mid-definition at `regCB_COLOR0_ATTRIB2_BASE_IDX`, so this is a partial view and the complete header likely continues with more `gc_gfxdec0` graphics registers.
- Manual edits would be high risk because the file appears table/generated and contains many dense numeric constants.

Study notes: read this file as a register map, not as executable logic. The most useful way to navigate it is by subsystem prefix: `CP` for command processor/rings/queues, `GCEA` for memory fabric/address decode, `GDS` for global data share resources, `DB/CB/PA/VGT/SPI/SX` for graphics pipeline state, and `DIDT/EDC/CAC` for power/error/throttling controls.

### Chunk 2: `chunk-821546a0bfe1-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`

This chunk is a partial view of an AMDGPU generated register-offset header for the GC 9.4.2 graphics IP. It contains only C preprocessor constants: each hardware register gets a `reg...` macro with a hex offset and a paired `reg..._BASE_IDX` macro selecting the register base index. The file is hardware ABI/binary-tooling relevant because these values encode the MMIO/register programming contract used by AMDGPU driver code and register tooling.

Important visible register groups are organized by `// addressBlock` comments. The chunk begins in a color-buffer section with `regCB_COLOR0_*` through `regCB_COLOR7_*`, covering render target base/ext addresses, views, info, attributes, DCC, CMASK, FMASK, and clear words. `gc_gfxudec` at base `0x30000` defines command processor, stream-out, primitive/stat counters, scratch registers, atomics, DMA, coherency, IB buffer, indirect draw/dispatch, VGT state, SQ thread trace, DB occlusion/Z-pass counters, GDS, and SPI config registers. `gc_grbmdec` at base `0x8000` defines GRBM control/status/reset/error/trap/scratch registers with `BASE_IDX 0`. `gc_hypdec` at base `0x3e000` covers CP/RLC microcode access, GRBM shadow/CAM access, and GPU IOV virtualization registers. `gc_padec` at base `0x8800` covers PA/VGT/IA/WD pipeline configuration, FIFO depths, trap-screen locks, binning controls, and rasterization enhancements. `gc_perfddec` and `gc_perfsdec` define performance counter data and selector/control registers across CP, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA/TD, TCP/TCC/TCA, CB, DB, RLC, and RMI. `gc_pwrdec` contains clock/power gating controls such as `CGTS_*`, `CGTT_*`, per-CU clock gating registers, and SQ throttling. `gc_rbdec` contains depth/color backend debug, redundancy, tile/macro-tile mode, address config, and CB hardware control registers. The visible tail starts `gc_rlcpdec` at base `0x3b000` with RLC control/status/safe-mode/timer registers before truncating.

Several symbols intentionally alias the same offset, which is important for readers and tooling. Examples include `regCP_ATOMIC_PREOP_LO` and `regCP_ME_ATOMIC_PREOP_LO` both at `0x205d`, GDS atomic ME aliases at `0x205f`-`0x2062`, and hypervisor/non-hypervisor microcode aliases such as `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` both at `0x5814`. These aliases likely reflect different naming contexts for the same physical register; consumers must not treat same-valued macros as accidental duplicates.

There are no visible includes, functions, structs, or runtime dependencies in this chunk. Integration is by textual inclusion into AMDGPU source that writes/reads registers through generated `reg*` names plus base index selection. The paired `_BASE_IDX` values are part of that integration contract: visible blocks use both `0` and `1`, so code must preserve the pair rather than using the raw offset alone.

Main risks are mechanical: wrong offsets, wrong base index, dropped aliases, or reordering during generation can break low-level hardware programming. Because the chunk is generated-looking and very dense, manual edits are high risk. Study this as a register map, not algorithmic code: learn the naming prefixes (`CP`, `GRBM`, `RLC`, `PA`, `VGT`, `CB`, `DB`, `SQ`, `GDS`, `SPI`) and the address-block boundaries first, then follow individual register families and their repeated low/high or select/data patterns.

### Chunk 3: `chunk-821546a0bfe1-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`

This chunk is a generated-style C header fragment defining register offset macros for AMD GPU Graphics Core `gc_9_4_2`. It contains only preprocessor constants: `reg...` symbols for MMIO/register offsets, paired `..._BASE_IDX` values, plus `ix...` symbols for indexed register spaces.

Important visible register groups are organized by `// addressBlock` comments with base addresses:

- RLC block continuation: `regRLC_*` around `0x4c18`-`0x4f30`, including interrupt/status, load balancing, power gating, GPM/SRM controls, SERDES access, clock counters, semaphores, UTCL1/UTCL2 controls, and EDC/DSM counters. These mostly use `_BASE_IDX 1`.
- `gc_rmi_rmidec`: `regRMI_*` controls/status/configuration around offsets `0x0780`-`0x07a0`.
- `gc_shdec`: shader-stage programming registers for PS/VS/GS/ES/HS/LS and compute dispatch registers. This includes shader program address/resource registers such as `regSPI_SHADER_PGM_LO_PS`, stage user data arrays `regSPI_SHADER_USER_DATA_*_0..31`, and compute dispatch configuration such as `regCOMPUTE_DIM_X`, `regCOMPUTE_PGM_LO`, `regCOMPUTE_RESOURCE_LIMITS`, and `regCOMPUTE_USER_DATA_0..15`.
- `gc_shsdec`: shader/SPI status, lifetime, load-balance, trap-screen, and CU mask registers.
- `gc_spipdec`: SPI arbitration, wave debug/trap controls, compute queue reset, and CU resource reservation registers.
- `gc_sqdec`: shader queue/SQC/LDS configuration, debug/status, trap base/memory address registers, instruction category aliases, thread trace words, resource descriptor words, and cache UTCL1 controls.
- `gc_tcdec`, `gc_tcpdec`, `gc_tpdec`: texture/cache pipeline controls, watchpoint registers, cache policies, EDC/DSM/status, and texture/data path control registers.
- `gc_utcl2_*`: ATC/VM L2, L2TLB, performance counters, VM context, invalidation engines, page table base/start/end address registers, shared PF/VF virtualization registers, and PCIe ATS controls.
- `gccacind`: indexed `ixGC_CAC_*` power/accounting weight/control symbols; the chunk ends truncated at `ixGC_CAC_WEIGHT_SPI_0`.

Dependencies are implicit C preprocessor usage only. Consumers likely include AMD DRM GPU driver code that uses these macros with register read/write helpers or register field headers. This file provides numeric ABI-like hardware offsets; it does not define bit fields, access functions, types, validation, or runtime behavior in the visible chunk.

Integration role: this header maps symbolic register names to hardware offsets and base-index selectors for the `gc_9_4_2` ASIC. Driver code can use these names instead of hard-coded addresses when programming shader state, compute dispatch state, cache/TLB behavior, VM contexts, RLC power management, debug/tracing, and performance counters.

Risks and caveats:

- The chunk begins mid-file with a dangling-looking `S_NONCU_MASTER_BUSY_1_BASE_IDX 1`, so surrounding macro context is unavailable.
- The chunk ends mid-definition at `#define ixGC_CAC_WEIGHT_SPI_0 0x`, so this partial view is not syntactically complete.
- Many distinct symbolic names intentionally share the same offset, especially SQ instruction category aliases at `0x037f` and thread-trace word aliases at `0x03b0`/`0x03b1`; consumers must know the selected indirect/indexed mode or interpretation.
- `_BASE_IDX` differs by block, commonly `0` for lower MMIO regions and `1` for higher/perf/VF-style regions. Mixing an offset with the wrong base index would target the wrong register aperture.
- Numeric values are hardware-contract data. Manual edits are high risk unless synchronized with the authoritative register database/spec.

Study notes: treat this file as register metadata, not logic. The main thing to learn is the naming taxonomy: `reg` for direct register offsets, `ix` for indexed registers, suffixes like `_LO/_HI`, `_CNTL`, `_STATUS`, `_EDC`, `_DSM`, `_PERFCOUNTER`, and repeated stage/user-data arrays. For compiler or ABI research, the shader program/resource/user-data and compute dispatch registers are the most directly relevant visible symbols.

### Chunk 4: `chunk-821546a0bfe1-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`

Purpose: this chunk is a generated-style AMD GPU register offset header for GC 9.4.2. It defines preprocessor constants mapping symbolic register names to numeric indirect-register offsets.

Important symbols/configuration:
- `ixGC_CAC_*`: many clock/activity counter or compute activity counter related weights, accumulators, and override registers for GC blocks such as `CB`, `CP`, `DB`, `GDS`, `LDS`, `PA`, `SPI`, `SQ`, `TCC`, `TCP`, `TD`, `VGT`, `WD`, `CU`, `EA`, `RMI`, and `UTCL2_*`.
- `ixEDC_STALL_PATTERN_*`, `ixPCC_STALL_PATTERN_*`, `ixPWRBRK_STALL_PATTERN_*`: stall/throttle/power-break pattern registers.
- `ixFIXED_PATTERN_PERF_COUNTER_*`: fixed-pattern performance counter control/counter registers.
- Address block comments identify distinct indirect spaces:
  - `secacind`, base `0x0`, with `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, `ixSE_CAC_OVR_VAL`.
  - `sqind`, base `0x0`, with SQ wave debug/status/register state offsets.
- `ixSQ_WAVE_*`: shader queue wave inspection/debug registers, including status, trap status, hardware ID, allocation, PC, instruction words, TTMP registers, `M0`, and `EXEC`.
- Several `ixSQ_INTERRUPT_WORD_*` aliases all map to `0x20c0`, indicating multiple semantic names for the same underlying offset.

Dependencies: this header has no visible includes or functions in the chunk. Its consumers depend on C preprocessor macros and likely combine these offsets with AMDGPU register access helpers elsewhere. The visible file ends with `#endif`, so the include guard was opened outside this chunk.

Integration role: these constants provide the ABI-like register naming layer used by driver code to read/write GPU hardware registers without embedding raw offsets at call sites. Correctness matters because the values are hardware contract data for a specific ASIC generation.

Risks:
- This is a partial chunk; the opening guard, earlier offsets, and any generation metadata are not visible.
- The first visible token `0016` appears to be a chunk boundary artifact or tail of a previous macro line, so it should not be interpreted independently.
- Duplicate offset aliases, especially `ixSQ_INTERRUPT_WORD_*`, are intentional-looking but risky for automated tooling that assumes one symbol per address.
- Manual edits are high risk: a wrong hex value would silently target the wrong hardware register.

Study notes:
- Treat this file as register-map data, not logic.
- Group symbols by address block and prefix when navigating.
- For driver call-site research, search for specific macro names rather than broad prefixes like `ixGC_CAC`, which will likely be noisy.
